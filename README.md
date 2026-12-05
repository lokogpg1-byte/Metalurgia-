# Metalurgia-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>Painel de PCP</title>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f1f5f9;
      color: #1e293b;
    }

    header {
      padding: 20px;
      background: #1e3a5f;
      color: white;
    }

    header h1 { margin: 0 0 6px; }
    header p { margin: 0; }

    main {
      max-width: 1000px;
      margin: auto;
      padding: 15px;
    }

    section {
      background: white;
      margin-bottom: 15px;
      padding: 16px;
      border-radius: 8px;
    }

    h2 { margin-top: 0; font-size: 1.2rem; }

    .campos {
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
      margin-top: 5px;
      padding: 10px;
      border: 1px solid #cbd5e1;
      border-radius: 5px;
      font-size: 1rem;
    }

    button {
      margin: 8px 5px 0 0;
      padding: 10px;
      border: 0;
      border-radius: 5px;
      background: #2563eb;
      color: white;
      font-size: 0.9rem;
      cursor: pointer;
