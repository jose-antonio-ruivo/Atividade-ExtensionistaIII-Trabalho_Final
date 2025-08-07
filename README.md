# Fácil Click — AE III (v1.1)
Projeto de inclusão digital para a terceira idade. Esta versão corresponde à **Atividade Extensionista III – Análise e Gerenciamento** (evolução da v1.0).

## Objetivo
Facilitar o uso do computador por idosos por meio de uma interface simples com botões grandes, leitura por voz e atalhos para serviços essenciais.

## Novidades da v1.1
- Botões de acesso rápido: **Meu INSS** e **Gov.br**.
- **Leitura por voz**: fala o nome do botão ao clicar.
- **Modo alto contraste** (suporte por design/ícones e fontes maiores).
- **Tecla de emergência** com acionamento via **WhatsApp** (arquivo `emergencia.txt` com número + DDD).
- Integração com **jogos do Windows**: Paciência, FreeCell, Mahjong e Campo Minado.
- Otimizações de resposta dos botões e organização visual.

## Estrutura
```
Atividade-ExtensionistaIII-Trabalho_Final/
├── src/                # Código-fonte (.py) e .spec
├── assets/             # Ícones/imagens .gif
├── README.md
└── CHANGELOG.md
```

## Requisitos
- Windows 10/11
- Python 3.10+
- Bibliotecas: `pyttsx3` (síntese de voz), `tkinter` (GUI)

Instalação de dependências:
```bash
pip install pyttsx3
```

## Execução
Dentro da pasta `src/`:
```bash
python ajustes.py
```
> Dica: o arquivo `emergencia.txt` deve conter **apenas números** com DDD (ex.: `11988887777`).

## Métricas (AE III)
- SLOC inicial ~210 → após Sprint 2 ~345 (crescimento modular).
- Projeção KSLOC: 0.6–0.8 para a AE IV, conforme novas funcionalidades.

## Gestão (Scrum simples + Kanban)
- Sprints curtos (5–7 dias), backlog priorizado, quadro Kanban (To Do / Doing / Done).
- Versionamento com Git e releases semânticos (v1.0 → v1.1).

## Referências
- v1.0 (AE II): https://github.com/jose-antonio-ruivo/Atividade-ExtensionistaII-Trabalho_Final
- Vídeo demo: https://www.youtube.com/watch?v=O8SgxlYGolA
