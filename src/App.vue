<script setup>
import { ref, reactive, computed, onMounted, nextTick, watch } from "vue";

const STORAGE_KEY = "catalogo_equipamentos_v1";


const form = reactive({
  nome: "",
  categoria: "",
  patrimonio: "",
  status: ""
});

const editingId = ref(null);
const equipamentos = ref([]);


const filters = reactive({
  categoria: "",
  status: "",
  query: ""
});

const nomeInput = ref(null);


function generateId() {
  return (
    Date.now().toString(36) +
    "-" +
    Math.floor(Math.random() * 10000).toString(36)
  );
}


function loadFromStorage() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    equipamentos.value = raw ? JSON.parse(raw) : [];
  } catch (e) {
    console.error("Erro ao ler localStorage", e);
    equipamentos.value = [];
  }
}

function saveToStorage() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(equipamentos.value));
  } catch (e) {
    console.error("Erro ao salvar localStorage", e);
  }
}


const isFormValid = computed(() => {
  return (
    form.nome.trim() !== "" &&
    form.categoria.trim() !== "" &&
    form.patrimonio.trim() !== "" &&
    (form.status === "disponível" || form.status === "emprestado")
  );
});

const isFormEmpty = computed(() => {
  return (
    form.nome === "" &&
    form.categoria === "" &&
    form.patrimonio === "" &&
    form.status === ""
  );
});


function onSubmit() {
  if (!isFormValid.value) return;

  if (editingId.value === null) {
    const newItem = {
      id: generateId(),
      nome: form.nome,
      categoria: form.categoria,
      patrimonio: form.patrimonio,
      status: form.status
    };
    equipamentos.value.push(newItem);
    saveToStorage();
    resetForm();
    nextTick(() => nomeInput.value && nomeInput.value.focus());
  } else {
    const idx = equipamentos.value.findIndex((e) => e.id === editingId.value);
    if (idx !== -1) {
      equipamentos.value[idx] = {
        ...equipamentos.value[idx],
        nome: form.nome,
        categoria: form.categoria,
        patrimonio: form.patrimonio,
        status: form.status
      };
      saveToStorage();
    }
    editingId.value = null;
    resetForm();
    nextTick(() => nomeInput.value && nomeInput.value.focus());
  }
}

function startEdit(item) {
  editingId.value = item.id;
  form.nome = item.nome;
  form.categoria = item.categoria;
  form.patrimonio = item.patrimonio;
  form.status = item.status;

  nextTick(() => {
    if (nomeInput.value) {
      nomeInput.value.focus();
      nomeInput.value.select();
    }
  });
}

function confirmRemove(id) {
  const item = equipamentos.value.find((e) => e.id === id);
  if (!item) return;
  const ok = window.confirm(
    `Remover "${item.nome}" (patrimônio: ${item.patrimonio})?`
  );
  if (!ok) return;
  equipamentos.value = equipamentos.value.filter((e) => e.id !== id);
  saveToStorage();
}

function resetForm() {
  form.nome = "";
  form.categoria = "";
  form.patrimonio = "";
  form.status = "";
  editingId.value = null;
}

const total = computed(() => equipamentos.value.length);
const totalDisponiveis = computed(
  () => equipamentos.value.filter((e) => e.status === "disponível").length
);
const totalEmprestados = computed(
  () => equipamentos.value.filter((e) => e.status === "emprestado").length
);


const filteredEquipamentos = computed(() => {
  const q = filters.query.trim().toLowerCase();
  return equipamentos.value.filter((e) => {
    if (filters.categoria && e.categoria !== filters.categoria) return false;
    if (filters.status && e.status !== filters.status) return false;
    if (q) {
      return (
        e.nome.toLowerCase().includes(q) ||
        e.patrimonio.toLowerCase().includes(q)
      );
    }
    return true;
  });
});

onMounted(() => {
  loadFromStorage();
});

watch(
  equipamentos,
  () => {
    saveToStorage();
  },
  { deep: true }
);
</script>

<template>
  <div class="container">
    <h1>Catálogo de Empréstimo de Equipamentos</h1>

   
    <section class="card">
      <h2>Formulário de equipamento</h2>
      <form @submit.prevent="onSubmit" novalidate>
        <div class="row">
          <div>
            <label for="nome">Nome *</label>
            <input
              id="nome"
              ref="nomeInput"
              v-model.trim="form.nome"
              type="text"
              required
            />
          </div>
          <div>
            <label for="categoria">Categoria *</label>
            <select id="categoria" v-model="form.categoria" required>
              <option value="">— selecione —</option>
              <option>Informática</option>
              <option>Medição</option>
              <option>Áudio/Visual</option>
              <option>Outros</option>
            </select>
          </div>
          <div>
            <label for="patrimonio">Patrimônio *</label>
            <input
              id="patrimonio"
              v-model.trim="form.patrimonio"
              type="text"
              required
            />
          </div>
          <div>
            <label for="status">Status *</label>
            <select id="status" v-model="form.status" required>
              <option value="">— selecione —</option>
              <option value="disponível">disponível</option>
              <option value="emprestado">emprestado</option>
            </select>
          </div>
        </div>

        <div class="controls">
          <button :disabled="!isFormValid" type="submit">
            <span v-if="editingId === null">Adicionar</span>
            <span v-else>Salvar</span>
          </button>
          <button type="button" @click="resetForm" :disabled="isFormEmpty">
            Limpar
          </button>
          <div style="margin-left: auto; font-size: 0.9rem">
            <span v-if="editingId === null">Modo: Adicionar</span>
            <span v-else>Modo: Editando (ID: {{ editingId }})</span>
          </div>
        </div>
      </form>

      <div class="counts">
        <div>Total: {{ total }}</div>
        <div>Disponíveis: {{ totalDisponiveis }}</div>
        <div>Emprestados: {{ totalEmprestados }}</div>
      </div>
    </section>

    <section class="card">
      <h2>Filtros</h2>
      <div class="row">
        <div>
          <label for="filterCategoria">Categoria</label>
          <select id="filterCategoria" v-model="filters.categoria">
            <option value="">Todas</option>
            <option>Informática</option>
            <option>Medição</option>
            <option>Áudio/Visual</option>
            <option>Outros</option>
          </select>
        </div>
        <div>
          <label for="filterStatus">Status</label>
          <select id="filterStatus" v-model="filters.status">
            <option value="">Todos</option>
            <option value="disponível">Disponível</option>
            <option value="emprestado">Emprestado</option>
          </select>
        </div>
        <div style="margin-left: auto">
          <label for="search">Buscar (nome / patrimônio)</label>
          <input
            id="search"
            v-model.trim="filters.query"
            type="text"
            placeholder="buscar..."
          />
        </div>
      </div>
    </section>

   
    <section class="card">
      <h2>Lista de equipamentos</h2>
      <div v-if="filteredEquipamentos.length === 0" class="empty">
        Nenhum equipamento encontrado. Adicione itens para começar!
      </div>
      <div v-else>
        <table>
          <thead>
            <tr>
              <th>Nome</th>
              <th>Categoria</th>
              <th>Patrimônio</th>
              <th>Status</th>
              <th style="width: 180px">Ações</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="eq in filteredEquipamentos" :key="eq.id">
              <td>{{ eq.nome }}</td>
              <td>{{ eq.categoria }}</td>
              <td>{{ eq.patrimonio }}</td>
              <td>
                <span
                  :class="eq.status === 'disponível' ? 'available' : 'borrowed'"
                >
                  {{ eq.status }}
                </span>
              </td>
              <td class="actions">
                <button @click="startEdit(eq)" type="button">Editar</button>
                <button @click="confirmRemove(eq.id)" type="button">
                  Remover
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<style>

body {
  font-family: 'Inter', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: pink;
  color: #333;
  margin: 0;
  padding: 20px;
}


h1 {
  font-size: 2rem;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 20px;
}

.card {
  background-color: #fff;
  padding: 24px;
  border-radius: 14px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
  margin-bottom: 24px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 25px rgba(0,0,0,0.08);
}

form .row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 16px;
}
label {
  font-size: 0.9rem;
  font-weight: 600;
  display: block;
  margin-bottom: 6px;
}
input[type="text"],
select {
  padding: 12px 14px;
  border: 1px solid #d1d5db;
  border-radius: 10px;
  min-width: 220px;
  font-size: 0.95rem;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}
input[type="text"]:focus,
select:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59,130,246,0.2);
  outline: none;
}

button {
  padding: 10px 18px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s ease;
}
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
button[type="submit"] {
  background-color: #3b82f6;
  color: #fff;
}
button[type="submit"]:hover:not(:disabled) {
  background-color: #2563eb;
  transform: translateY(-1px);
}
button[type="button"] {
  background-color: #f3f4f6;
  color: #111827;
}
button[type="button"]:hover:not(:disabled) {
  background-color: #e5e7eb;
  transform: translateY(-1px);
}
.controls {
  display: flex;
  gap: 12px;
  align-items: center;
}

.counts {
  display: flex;
  gap: 24px;
  margin-top: 12px;
  font-weight: 600;
  color: #1f2937;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 16px;
  background-color: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0,0,0,0.03);
}
th, td {
  padding: 14px 12px;
  text-align: left;
  border-bottom: 1px solid #e5e7eb;
}
th {
  background-color: #f9fafb;
  font-weight: 700;
  color: #374151;
}
tr:hover {
  background-color: #f3f4f6;
  transition: background-color 0.2s ease;
}

.available {
  color: #065f46;
  background-color: #d1fae5;
  padding: 6px 12px;
  border-radius: 8px;
  font-weight: 600;
}
.borrowed {
  color: #b91c1c;
  background-color: #fee2e2;
  padding: 6px 12px;
  border-radius: 8px;
  font-weight: 600;
}

.empty {
  text-align: center;
  color: #6b7280;
  padding: 20px 0;
  font-style: italic;
  font-weight: 500;
}

.row > div select,
.row > div input[type="text"] {
  width: 100%;
}

@media (max-width: 768px) {
  form .row {
    flex-direction: column;
  }
  .controls {
    flex-direction: column;
    gap: 10px;
  }
}

</style>