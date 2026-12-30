# Mapa de Sala Online

Sistema web para montar e visualizar a grade de carteiras de uma sala de aula por **turma, turno e sala**. O professor(a) seleciona o turno, confere a lista de alunos, ajusta a disposição das carteiras e mantém a grade sempre sincronizada.

> 📋 Substitua os trechos em **maiúsculo entre colchetes** (ex.: `[NOME-REPO]`) pelos dados reais do projeto.

---

## Índice

- [Visão geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Tecnologia sugerida](#tecnologia-sugerida)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Estrutura de pastas sugerida](#estrutura-de-pastas-sugerida)
- [Regras do mapa da sala](#regras-do-mapa-da-sala)
- [Roadmap](#roadmap)
- [Dados, privacidade e LGPD](#dados-privacidade-e-lgpd)
- [Personalização](#personalização)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

---

## Visão geral

A tela principal é o mapa da sala: no topo ficam os controles de turno, sala e ações da grade; abaixo, a faixa da lousa e os cartões dos alunos organizados em fileiras e colunas. Cada cartão representa uma carteira e mostra o número da posição e o nome do aluno.

Objetivos:

- Visualizar rapidamente quem está em cada cadeira.
- Alternar entre os turnos **Manhã** e **Tarde** sem perder a grade de cada um.
- Ajustar a grade sem depender de planilha ou papel.
- Manter os dados salvos e sincronizados entre dispositivos.

## Funcionalidades

### Já implementadas

- Seletor de **turno** (Manhã / Tarde).
- Seletor de **sala** (Sala 1, Sala 2, …).
- Grade de carteiras com os nomes dos alunos.
- Botão **Lista de Alunos**.
- Botão **Ajustar Grade**.
- Botão **Esvaziar Sala** (com confirmação recomendada).
- Indicador visual de **Sincronizado**.
- Etiqueta da posição da cadeira (fileira × coluna, ex.: `1×1`).

### Melhorias em planejamento

- Arrastar e soltar para trocar de carteira.
- Estados visuais por aluno: presente, falta, falta justificada, apoio especial, vaga.
- Avatar com iniciais e contador de ocupação (ex.: 28/30 lugares).
- Painel lateral com a ficha do aluno.
- Busca de aluno por nome (atalho `Ctrl+K`).
- Salvar a grade por data/semana e restaurar versões anteriores.
- Exportar a grade em PDF e CSV.
- Modo de chamada rápida diretamente no mapa.

## Tecnologia sugerida

> Ajuste conforme o que já está no seu código. Se for HTML/CSS/JS puro, apague a seção de build e use a opção "Versão estática" no final.

| Camada | Sugestão | Observação |
| --- | --- | --- |
| Front-end | React + Vite + Tailwind CSS | Componentes simples: cabeçalho, grade, cartão |
| Dados e autenticação | Supabase (PostgreSQL + Auth + RLS) | Cada professor vê apenas as próprias turmas |
| Armazenamento local de teste | `localStorage` | Usado nas versões iniciais antes do backend |
| Hospedagem do frontend | Vercel / Netlify | Deploy automático a partir do GitHub |
| Formatos de saída | jsPDF / biblioteca de CSV | PDF da grade com nomes; CSV da lista |

## Pré-requisitos

- Node.js 18+ (se usar React/Vite).
- Conta no GitHub.
- Projeto Supabase criado (etapa posterior, opcional no início).
- Navegador atual (Chrome, Edge, Firefox).

## Instalação e execução

```bash
# 1. Clonar o repositório
git clone https://github.com/[SEU-USUARIO]/[NOME-REPO].git
cd [NOME-REPO]

# 2. Instalar as dependências
npm install

# 3. Copiar as variáveis de ambiente
cp .env.example .env

# 4. Preencher o .env (ver tabela abaixo) e rodar em desenvolvimento
npm run dev
```

O endereço local costuma ser `http://localhost:5173`.

Build de produção:

```bash
npm run build
npm run preview
```

### Versão estática (HTML/CSS/JS puro)

Se o projeto não usar npm, basta abrir o `index.html` no navegador ou servir com:

```bash
python3 -m http.server 5173
# acesse http://localhost:5173
```

## Variáveis de ambiente

Arquivo `.env.example`:

```env
# Supabase (preencha depois de criar o projeto em supabase.com)
VITE_SUPABASE_URL=sua-url-do-projeto
VITE_SUPABASE_ANON_KEY=sua-chave-anonima

# Dados da turma (opcional)
VITE_DEFAULT_CLASSROOM=Sala 1
VITE_DEFAULT_SHIFT=Manhã
```

> Nunca commite o arquivo `.env` com chaves reais. Mantenha apenas o `.env.example` no repositório.

## Estrutura de pastas sugerida

```text
[NOME-REPO]/
├── index.html
├── package.json
├── .env.example
├── .gitignore
├── README.md
├── public/
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── components/
    │   ├── Header.jsx            # turnos, sala, ações
    │   ├── ShiftToggle.jsx        # Manhã / Tarde
    │   ├── RoomSelect.jsx        # seletor de sala
    │   ├── BoardStrip.jsx         # faixa da lousa / frente da sala
    │   ├── SeatGrid.jsx           # grade fileiras × colunas
    │   ├── SeatCard.jsx           # cartão da carteira
    │   └── StudentPanel.jsx       # ficha lateral do aluno
    ├── data/
    │   └── students.sample.js     # nomes fictícios para teste
    ├── hooks/
    │   └── useSeatMap.js          # estado da grade e salvamento
    ├── services/
    │   └── supabase.js            # conexão com o Supabase
    └── styles/
        └── globals.css
```

## Regras do mapa da sala

- A grade é organizada em **fileiras × colunas** (ex.: 6 × 5 = 30 carteiras).
- A etiqueta `fileira×coluna` identifica cada posição (1×1, 1×2, …).
- A **lousa** fica na parte frontal; a porta e a mesa do(a) professor(a) podem ser indicadas nas bordas.
- Cada turno mantém a própria grade: a Manhã e a Tarde não compartilham as mesmas posições.

Legenda sugerida de estados do cartão:

| Estado | Cor sugerida | Significado |
| --- | --- | --- |
| Presente | Verde claro | Aluno na carteira no dia atual |
| Falta | Vermelho/cinza | Ausência registrada |
| Justificada | Amarelo | Falta com justificativa |
| Apoio | Azul com ícone | Necessidade de atendimento/recurso |
| Vaga | Tracejado | Carteira sem aluno |

> As cores nunca devem ser o único sinal: cada estado também deve ter ícone ou texto acessível.

## Roadmap

### Fase 1 — Visão atual
- [x] Seleção de turno e sala
- [x] Grade com nomes dos alunos
- [x] Lista de alunos, ajustar grade, esvaziar sala
- [x] Indicador de sincronização (ou salvamento local)

### Fase 2 — Experiência visual
- [ ] Cartões com avatar, número da cadeira e nome em duas linhas
- [ ] Estados dos cartões com legenda
- [ ] Arrastar e soltar das carteiras
- [ ] Contador de lugares ocupados/vagos
- [ ] Confirmação ao esvaziar a sala

### Fase 3 — Dados e integração
- [ ] Login do professor (Supabase Auth)
- [ ] Banco de alunos e turmas com permissão por usuário (RLS)
- [ ] Salvamento automático e histórico de grades
- [ ] Exportar PDF e CSV

### Fase 4 — Pedagógico
- [ ] Chamada rápida no mapa
- [ ] Ficha do aluno com faltas e observações
- [ ] Filtros por status e busca por nome
- [ ] Responsividade para tablets e celulares

## Dados, privacidade e LGPD

- Os nomes de alunos envolvem dados de menores: **não commite nomes reais** no GitHub; use a pasta `data/students.sample.js` com nomes fictícios.
- O `.gitignore` deve incluir `.env`, arquivos com dados reais e exportações com nomes de alunos.
- Quando houver backend, cada professor deve acessar somente suas turmas (Row Level Security no Supabase).
- Evite expor fotos dos alunos publicamente; prefira avatares com iniciais.
- Registre no sistema quem alterou a grade e quando.

## Licença

Este projeto é de uso interno da instituição/equipe. Defina a licença pública (ex.: MIT) apenas se o código for compartilhado externamente.

---
