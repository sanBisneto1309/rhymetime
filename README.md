# 🎵 RhymeTime

> **The Rhyme Search Engine** — encontre rimas em 6 idiomas com fonética real e IA.

![RhymeTime Screenshot](https://img.shields.io/badge/status-live-brightgreen?style=flat-square) ![HTML](https://img.shields.io/badge/HTML-single--file-orange?style=flat-square&logo=html5) ![Claude API](https://img.shields.io/badge/Claude-Sonnet-blueviolet?style=flat-square) ![RhymeBrain](https://img.shields.io/badge/RhymeBrain-API-gold?style=flat-square)

---

## ✨ Sobre o projeto

RhymeTime é um buscador de rimas com design editorial artístico, pensado para músicos, poetas e qualquer pessoa que precise de palavras que soem bem juntas. Funciona como o **"Google das rimas"** — digita uma palavra, escolhe o idioma, e recebe os resultados agrupados por padrão fonético com classificação gramatical.

**Desenvolvido como projeto de portfólio**, com foco em integração de APIs externas, UX criativo e arquitetura de fallback resiliente.

---

## 🚀 Funcionalidades

- 🔍 **Busca de rimas** por palavra em 6 idiomas
- 🧠 **Dupla fonte de dados** — RhymeBrain (fonética real) + Claude AI (agrupamento e classificação)
- 🗂️ **Agrupamento por sufixo fonético** com tipo gramatical de cada palavra
- 📋 **Copiar palavra com um clique** — toast de confirmação visual
- 🕓 **Histórico de buscas** persistido via `localStorage`
- 🌐 **6 idiomas suportados:** Português (BR), English (US), Español, Français, Italiano, Deutsch
- ♻️ **Retry automático** com até 3 tentativas em caso de falha de rede ou sobrecarga da API
- 🎨 **Design editorial artístico** com cursor personalizado, tipografia selecionada e animações CSS

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | HTML5 · CSS3 · JavaScript (Vanilla) |
| IA / NLP | [Anthropic Claude API](https://docs.anthropic.com) (claude-sonnet) |
| Rimas fométicas | [RhymeBrain API](https://rhymebrain.com/api.html) |
| Tipografia | Google Fonts — Playfair Display · Bebas Neue · DM Mono |
| Deploy | GitHub Pages |

---

## 🔄 Arquitetura de busca

```
Usuário digita uma palavra
        │
        ▼
 RhymeBrain API  ──→  retorna lista de palavras com score fonético
 (lang=pt/en/etc)
        │
        │  ≥ 3 resultados?
       YES ──→  Claude AI  ──→  agrupa por sufixo + classifica tipos gramaticais
        │                             │
        │                             ▼
        │                      Renderiza resultados
        │                      (badge: RhymeBrain · Claude AI)
        │
        NO ──→  Claude AI (standalone)  ──→  gera rimas do zero
                                              (badge: Claude AI)
```

A RhymeBrain usa machine learning fonético — calcula rimas por similaridade sonora real, não por padrão de sufixo. O Claude recebe essa lista e organiza em grupos com contexto linguístico.

---

## 📁 Estrutura do projeto

```
rhymetime/
└── index.html          # Aplicação completa (single-file)
└── README.md
```

O projeto é intencionalmente um **single-file HTML** — sem bundler, sem dependências, sem `node_modules`. Basta abrir no browser ou fazer deploy estático.

---

## ⚙️ Como rodar localmente

```bash
# 1. Clone o repositório
git clone https://github.com/sanBisneto1309/rhymetime.git
cd rhymetime

# 2. Abra no browser (sem necessidade de servidor)
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

> **Nota:** A aplicação faz chamadas diretas à Anthropic API e à RhymeBrain API a partir do browser. A chave da API Anthropic é injetada automaticamente pela plataforma Claude.ai — para rodar fora dela, você precisaria adaptar o fetch para passar sua própria `x-api-key`.

---

## 🌐 Deploy no GitHub Pages

```bash
# 1. Crie o repositório no GitHub (ex: rhymetime)

# 2. Inicialize e suba o código
git init
git add .
git commit -m "feat: initial RhymeTime release"
git branch -M main
git remote add origin https://github.com/sanBisneto1309/rhymetime.git
git push -u origin main

# 3. No GitHub → Settings → Pages
#    Source: Deploy from branch → main → / (root) → Save
```

O site estará disponível em: `https://sanBisneto1309.github.io/rhymetime/`

---

## 🗺️ Roadmap

- [ ] Cache local de resultados por palavra + idioma (evitar chamadas repetidas)
- [ ] Modo escuro / claro alternável
- [ ] Compartilhar resultado via link
- [ ] Integração com API do Dicio.com.br para definições em PT-BR
- [ ] Exportar lista de rimas como `.txt` para uso em DAWs e editores

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

<div align="center">
  <sub>Feito com ♩ por <a href="https://github.com/sanBisneto1309">Antônio Santiago</a></sub>
</div>
