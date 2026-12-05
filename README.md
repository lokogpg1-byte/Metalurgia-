<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Painel de PCP</title>

<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #1e293b;
  }
  header {
    background: #1e3a5f;
    color: white;
    padding: 20px;
  }
  h1, h2 { margin-top: 0; }
  main { max-width: 900px; margin: auto; padding: 15px; }
  section {
    background: white;
    padding: 16px;
    margin-bottom: 15px;
    border-radius: 8px;
  }
  label { display: block; margin-top: 10px; font-weight: bold; }
  input {
    width: 100%;
    box-sizing: border-box;
    padding: 10px;
    margin-top: 5px;
    border: 1px solid #cbd5e1;
    border-radius: 5px;
    font-size: 16px;
  }
  button {
    margin-top: 12px;
    padding: 10px;
    border: 0;
    border-radius: 5px;
    background: #2563eb;
    color: white;
    font-size: 15px;
  }
  button.excluir { background: #b91c1c; }
  .tabela { overflow-x: auto; }
  table { border-collapse: collapse; width: 100%; min-width: 650px; }
  th, td { padding: 10px; border-bottom: 1px solid #ddd; text-align: left; }
  th { background: #e2e8f0; }
  .nota { color: #475569; font-size: 14px; line-height: 1.4; }
</style>
</head>

<body>
<header>
  <h1>Painel de PCP</h1>
  <p>Controle de placas em estoque</p>
</header>

<main>
  <section>
    <h2>Resumo</h2>
    <p>Registros: <strong id="registros">0</strong></p>
    <p>Placas em estoque: <strong id="total">0</strong></p>
  </section>

  <section>
    <h2>Importar Excel do SAP</h2>
    <input id="arquivo" type="file" accept=".xlsx,.xls">
    <p class="nota">
      Na primeira aba, a primeira linha deve conter: Grau, Quantidade,
      Vazamento, Comprimento e Largura. As medidas devem estar em milímetros.
      A importação substituirá os dados atuais após sua confirmação.
    </p>
  </section>

  <section>
    <h2>Cadastrar placa</h2>
    <form id="formulario">
      <label>Grau <input id="grau" required></label>
      <label>Quantidade <input id="quantidade" type="number" min="0" step="1" required></label>
      <label>Vazamento <input id="vazamento" required></label>
      <label>Comprimento (mm) <input id="comprimento" type="number" min="0.01" step="any" required></label>
      <label>Largura (mm) <input id="largura" type="number" min="0.01" step="any" required></label>
      <button type="submit">Salvar placa</button>
    </form>
  </section>

  <section>
    <h2>Placas cadastradas</h2>
    <label for="busca">Buscar grau ou vazamento</label>
    <input id="busca" type="search">

    <div class="tabela">
      <table>
        <thead>
          <tr>
            <th>Grau</th>
            <th>Quantidade</th>
            <th>Vazamento</th>
            <th>Comprimento (mm)</th>
            <th>Largura (mm)</th>
            <th>Ação</th>
          </tr>
        </thead>
        <tbody id="tabela"></tbody>
      </table>
    </div>

    <p class="nota">
      Os dados ficam salvos apenas no navegador deste aparelho.
      Limpar os dados do navegador pode apagá-los.
    </p>
  </section>
</main>

<script src="https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js"></script>

<script>
const chave = "pcp_placas_v1";
const formulario = document.getElementById("formulario");
const tabela = document.getElementById("tabela");
const busca = document.getElementById("busca");
const arquivo = document.getElementById("arquivo");
let placas = [];

try {
  const dados = JSON.parse(localStorage.getItem(chave) || "[]");
  if (Array.isArray(dados)) placas = dados;
} catch (erro) {
  alert("Não foi possível carregar os dados salvos.");
}

function salvar(novosDados) {
  try {
    localStorage.setItem(chave, JSON.stringify(novosDados));
    placas = novosDados;
    mostrar();
    return true;
  } catch (erro) {
    alert("Não foi possível salvar os dados neste navegador.");
    return false;
  }
}

function mostrar() {
  document.getElementById("registros").textContent = placas.length;
  document.getElementById("total").textContent = placas.reduce(
    (soma, placa) => soma + Number(placa.quantidade), 0
  ).toLocaleString("pt-BR");

  tabe
