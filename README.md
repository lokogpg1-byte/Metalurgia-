# Metalurgia-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Painel de PCP - Metalurgia</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background: #f1f5f9;
      color: #1e293b;
      font-family: Arial, sans-serif;
    }

    header {
      padding: 22px 16px;
      background: #1e3a5f;
      color: white;
    }

    header h1 {
      margin: 0 0 6px;
      font-size: 1.5rem;
    }

    header p {
      margin: 0;
      color: #dbeafe;
      font-size: 0.95rem;
    }

    main {
      max-width: 1100px;
      margin: 20px auto;
      padding: 0 12px;
    }

    .painel {
      margin-bottom: 16px;
      padding: 16px;
      border-radius: 8px;
      background: white;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    }

    h2 {
      margin: 0 0 15px;
      font-size: 1.15rem;
    }

    .campos,
    .resumo {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 12px;
    }

    label {
      display: block;
      font-size: 0.9rem;
      font-weight: bold;
    }

    input {
      width: 100%;
      margin-top: 6px;
      padding: 10px;
      border: 1px solid #cbd5e1;
      border-radius: 5px;
      font: inherit;
    }

    input:focus {
      outline:
