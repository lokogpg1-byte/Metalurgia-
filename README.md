<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Painel de PCP</title>
<style>
body{font:16px Arial;background:#f1f5f9;color:#1e293b;margin:0}
header{background:#1e3a5f;color:white;padding:20px}
main{max-width:900px;margin:auto;padding:15px}
section{background:white;padding:16px;margin-bottom:15px;border-radius:8px}
label{display:block;margin:10px 0}
input{display:block;box-sizing:border-box;width:100%;padding:10px;margin-top:5px}
button{background:#2563eb;color:white;border:0;padding:10px;margin:8px 4px 0 0;border-radius:5px}
.tabela{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:600px}
th,td{padding:8px;border-bottom:1px solid #ddd;text-align:left}
th{background:#e2e8f0}
small{line-height:1.5}
</style>
</head>
<body>
<header><h1>Painel de PCP</h1>Controle de placas em estoque</header>
<main>
<section>
<h2>Resumo</h2>
<p>Registros: <strong id="registros">0</strong></p>
<p>Total em estoque: <strong id="total">0</strong></p>
</section>

<section>
<h2>Importar Excel do SAP</h2>
<input id="arquivo" type="file" accept=".xlsx,.xls">
<p><small>Na primeira aba, use os cabeçalhos: Grau, Quantidade,
Vazamento, Comprimento e Largura. Medidas em milímetros.
A importação substitui os dados atuais após confirmação.</small></p>
</section>

<section>
<h2>Cadastrar placa</h2>
<form id="formulario">
<label>Grau<input id="grau" required></label>
<label>Quantidade<input id="quantidade" type="number" min="0" step="1" required></label>
<label>Vazamento<input id="vazamento" required></label>
<label>Comprimento (mm)<input id="comprimento" type="number" min="0.01" step="any" required></label>
<label>Largura (mm)<input id="largura" type="number" min="0.01" step="any" required></label>
<button type="submit">Salvar placa</button>
</form>
</section>

<section>
<h2>Placas cadastradas</h2>
<label>Buscar grau ou vazamento<input id="busca" type="search"></label>
<div class="tabela">
<table>
<thead><tr><th>Grau</th><th>Quantidade</th><th>Vazamento</th>
<th>Comprimento (mm)</th><th>Largura (mm)</th><th>Ação</th></tr></thead>
<tbody id="tabela"></tbody>
</table>
</div>
<p><small>Os dados ficam apenas neste navegador. Limpar os dados do
navegador pode apagá-los.</small></p>
</section>
</main>

<script src="https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js"></script>
<script>
const chave = "pcp_placas_v1";
const campos = ["grau", "quantidade", "vazamento", "comprimento", "largura"];
const $ = id => document.getElementById(id);
let placas = [];

try {
  const dados = JSON.parse(localStorage.getItem(chave) || "[]");
  if (Array.isArray(dados)) placas = dados;
} catch (e) {
  alert("Não foi possível carregar os dados salvos.");
}

function salvar(dados) {
  try {
    localStorage.setItem(chave, JSON.stringify(dados));
    placas = dados;
    mostrar();
    return true;
  } catch (e) {
    alert("Não foi possível salvar os dados neste navegador.");
    return false;
  }
}

function mostrar() {
  $("registros").textContent = placas.length;
  $("total").textContent = placas.reduce((s, p) => s + Number(p.quantidade), 0)
    .toLocaleString("pt-BR");
  const tabela = $("tabela");
  tabela.replaceChildren();
  const busca = $("busca").value.trim().toLowerCase();

  placas.forEach((placa, indice) => {
    if (!(placa.grau + " " + placa.vazamento).toLowerCase().includes(busca)) return;
    const linha = document.createElement("tr");
    campos.forEach(campo => {
      const celula = document.createElement("td");
      celula.textContent = placa[campo];
      linha.appendChild(celula);
    });
    const celula = document.createElement("td");
    const botao = document.createElement("button");
    botao.textContent = "Excluir";
    botao.onclick = () => {
      if (confirm("Excluir este registro?"))
        salvar(placas.filter((_, i) => i !== indice));
    };
    celula.appendChild(botao);
    linha.appendChild(celula);
    tabela.appendChild(linha);
  });
}

$("busca").addEventListener("input", mostrar);

$("formulario").addEventListener("submit", evento => {
  evento.preventDefault();
  const placa = {
    grau: $("grau").value.trim(),
    quantidade: Number($("quantidade").value),
    vazamento: $("vazamento").value.trim(),
    comprimento: Number($("comprimento").value),
    largura: Number($("largura").value)
  };
  if (!valida(placa)) {
    alert("Confira os campos preenchidos.");
    return;
  }
  if (salvar([...placas, placa])) evento.target.reset();
});

function valida(p) {
  return p.grau && p.vazamento &&
    Number.isSafeInteger(p.quantidade) && p.quantidade >= 0 &&
    Number.isFinite(p.comprimento) && p.comprimento > 0 &&
    Number.isFinite(p.largura) && p.largura > 0;
}

function normalizar(valor) {
  return String(valor ?? "").normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "").trim().toLowerCase();
}

function numero(valor) {
  if (typeof valor === "number") return valor;
  const texto = String(valor ?? "").trim().replace(/\s/g, "");
  if (!texto) return NaN;
  if (texto.includes(",") && texto.includes(".")) {
    return Number(texto.lastIndexOf(",") > texto.lastIndexOf(".")
      ? texto.replace(/\./g, "").replace(",", ".")
      : texto.replace(/,/g, ""));
  }
  return Number(texto.replace(",", "."));
}

$("arquivo").addEventListener("change", async evento => {
  const input = evento.target;
  if (!input.files.length) return;

  try {
    if (typeof XLSX === "undefined")
      throw new Error("A biblioteca de Excel não carregou. Confira a internet.");

    const pasta = XLSX.read(await input.files[0].arrayBuffer());
    if (!pasta.SheetNames.length) throw new Error("O arquivo não contém abas.");

    const linhas = XLSX.utils.sheet_to_json(
      pasta.Sheets[pasta.SheetNames[0]],
      {header: 1, defval: "", blankrows: true}
    );
    if (linhas.length < 2) throw new Error("A primeira aba não contém dados.");

    const cabecalhos = linhas[0].map(normalizar);
    const indices = campos.map(campo => cabecalhos.indexOf(campo));
    if (indices.includes(-1))
      throw new Error("Confira os cabeçalhos exigidos na primeira linha.");

    const importadas = [];
    linhas.slice(1).forEach((linha, i) => {
      if (linha.every(valor => String(valor).trim() === "")) return;
      const valor = campo => linha[indices[campos.indexOf(campo)]] ?? "";
      const placa = {
        grau: String(valor("grau")).trim(),
        quantidade: numero(valor("quantidade")),
        vazamento: String(valor("vazamento")).trim(),
        comprimento: numero(valor("comprimento")),
        largura: numero(valor("largura"))
      };
      if (!valida(placa))
        throw new Error("Confira os dados na linha " + (i + 2) + ".");
      importadas.push(placa);
    });

    if (!importadas.length) throw new Error("Não há placas para importar.");
    if (confirm("Importar " + importadas.length +
      " registro(s) e substituir os dados atuais?")) {
      if (salvar(importadas)) alert("Importação concluída!");
    }
  } catch (erro) {
    alert("Não foi possível importar: " + erro.message);
  } finally {
    input.value = "";
  }
});

mostrar();
</script>
</body>
</html>
