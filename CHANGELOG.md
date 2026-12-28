# Changelog

Mudanças relevantes do SkyWave SDR, no formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

Este histórico foi reconstruído em 2026-12-19 a partir do `git log`. Até essa data não
havia versões nem tags; as seções seguem a data dos commits.

## 2026-10-12

### Adicionado

- Revisão de hardware D1: placa de controle (ESP32-S3, OLED, PTT, USB, áudio), HF I/Q,
  módulos VHF/UHF com DRA818 e quatro cartuchos de filtro HF (40/20/15/10 m), em oito
  projetos KiCad roteados (`fd55fdf`).
- BOM por referência, circuito-fonte `design.json`, fontes dos fabricantes, Gerber/Excellon
  de protótipo, montagem STEP e gabinete paramétrico STEP/STL (`fd55fdf`).
- Relatórios de ERC/DRC, simulações ngspice dos filtros, tolerâncias LC e verificação
  mecânica em `hardware/d1/reports` (`fd55fdf`).
- Scripts de geração e verificação em `tools/hardware` (`fd55fdf`).
- Testes de contratos dos artefatos (`tests/hardware_test.py`) e a etapa correspondente
  no CI (`fd55fdf`).
- `.gitattributes` marcando os artefatos gerados de hardware (`fd55fdf`).
- Firmware de interface para ESP32-S3: variantes SH1106 e SSD1306, sintonia por botões,
  console serial, watchdog e PTT com timeout de 30 s, com TX bloqueado (`41b3f46`, PR #1).
- Arquitetura modular do rádio, BOM inicial e referências em `hardware/` (`41b3f46`).
- Testes nativos da lógica de controle e CI no GitHub Actions (`41b3f46`).
- Estrutura inicial do projeto: licença MIT, README e `.gitignore` (`6c99278`).

### Alterado

- Firmware passa a mapear TX_ARM, seleção de módulo, PD dos DRA e resets de codec e
  quadratura, todos mantidos em estado seguro no boot; a tela identifica a revisão D1
  (`fd55fdf`).
- README reescrito com a arquitetura D1, o estado de validação e os próximos passos
  (`fd55fdf`).
