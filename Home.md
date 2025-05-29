<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RanchoMC - Servidor Minecraft</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0; padding: 0; box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: url("rancho.png") no-repeat center center fixed;
      background-size: cover;
      color: #fff;
      min-height: 100vh;
      position: relative;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.6);
      z-index: -1;
    }

    .sidebar {
      position: fixed;
      width: 240px;
      height: 100vh;
      background-color: rgba(0,0,0,0.7);
      padding: 20px;
      border-right: 2px solid #333;
      overflow-y: auto;
    }

    .sidebar h2 {
      font-size: 24px;
      color: #FFD369;
      margin-bottom: 20px;
    }

    .sidebar a {
      display: block;
      color: #ddd;
      text-decoration: none;
      margin: 10px 0;
      padding: 10px;
      border-radius: 6px;
      transition: 0.3s;
    }

    .sidebar a:hover {
      background: #FFD369;
      color: #000;
    }

    .content {
      margin-left: 260px;
      padding: 40px;
    }

    section {
      margin-bottom: 60px;
    }

    section h1, section h2 {
      color: #FFD369;
      margin-bottom: 15px;
    }

    section p {
      font-size: 16px;
      line-height: 1.6;
    }

    footer {
      text-align: center;
      margin-top: 40px;
      color: #aaa;
      font-size: 14px;
    }

    @media (max-width: 768px) {
      .sidebar {
        position: relative;
        width: 100%;
        height: auto;
        border: none;
      }
      .content {
        margin-left: 0;
        padding: 20px;
      }
    }
  </style>
</head>
<body>

  <div class="sidebar">
    <h2>RanchoMC</h2>
    <a href="#inicio">🏠 Início</a>
    <a href="#sobre">📖 Sobre</a>
    <a href="#regras">📜 Regras</a>
    <a href="#como-jogar">🕹️ Como Jogar</a>
    <a href="#clans">⚔️ Clãs</a>
    <a href="#mcmmo">💪 mcMMO</a>
    <a href="#loja">🛒 Loja</a>
    <a href="#contato">📬 Contato</a>
  </div>

  <div class="content">
 