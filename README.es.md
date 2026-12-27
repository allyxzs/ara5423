# 🎲 ARA 5423 · Guía · Juegos en Familia

[![CI](https://github.com/allyxzs/ara5423/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5423/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5423/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5423/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5423/)

## Acerca de
Agente local-first y trilingüe para **Juegos en Familia** en el rol de **Guía**. Registra momentos y arma la retrospectiva.

- 🎲 Fundamentos de juegos en familia
- 🎲 Plan semanal de juegos en familia
- 🎲 Lista de verificación de juegos en familia
- 🎲 Notas de juegos en familia

## Captura
![ARA 5423 screenshot](docs/screenshot.png)

## Demostración
![ARA 5423 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Ningún dato de niños sale de este dispositivo; contenido educativo según seguridad infantil.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5423.cr` with specs in `spec/ara5423_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
