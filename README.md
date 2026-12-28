<p align="center"><a href="https://erickfcorrea.github.io/Tradutor/"><img src="docs/readme/banner.webp" alt="Tradutor: digite ou fale em português e leia em outro idioma" width="100%"></a></p>

<p align="center">
  <a href="https://erickfcorrea.github.io/Tradutor/"><img src="https://img.shields.io/badge/Usar%20o%20tradutor-c98a2b?style=for-the-badge" alt="Usar o tradutor"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-CSS-1b1712?style=flat-square&logo=html5" alt="HTML e CSS">
  <img src="https://img.shields.io/badge/JavaScript-1b1712?style=flat-square&logo=javascript" alt="JavaScript">
  <img src="https://img.shields.io/badge/sem%20instala%C3%A7%C3%A3o-1b1712?style=flat-square" alt="Sem instalação">
</p>

# Tradutor

Página que traduz do português para outros idiomas. Você digita ou fala, escolhe o idioma e lê a tradução. Fiz como projeto de estudo com o DevClub.

## Funcionando

<p align="center"><img src="docs/readme/demo.gif" alt="A frase Bom dia! Que tal um café? é traduzida para o inglês e depois para o japonês" width="85%"></p>

## Idiomas

Inglês, alemão, japonês, espanhol, francês e italiano. O texto de origem é sempre em português.

## Como funciona

1. O texto vai para a API gratuita do [MyMemory](https://mymemory.translated.net/), que devolve a tradução.
2. No botão do microfone, o navegador transforma a sua fala em texto e já traduz.

A tradução precisa de internet. A entrada por voz usa o reconhecimento de fala do navegador (`webkitSpeechRecognition`), que funciona no Chrome e não existe em todos os navegadores. Não digite dados pessoais: o texto é enviado para o MyMemory.

## Rodar no computador

Baixe o repositório e abra o `index.html` no navegador. Não precisa instalar nada.

| Arquivo | Cuida de |
| --- | --- |
| `index.html` | A página |
| `styles.css` | A aparência |
| `script.js` | A tradução e a voz |
