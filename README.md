# Ferramenta de apoio ao capítulo 8

Ferramenta didática em PT-PT para apoiar estudantes na compreensão dos movimentos no balanço bancário, com foco em:

- momentos temporais `t0`, `t1` e `t2`
- compensação (netting) e operações que não passam por netting
- leitura de lançamentos a débito e a crédito
- contas T por operação e por banco (quando existem várias instituições)

## Objetivo pedagógico

A aplicação apresenta exercícios por nível de dificuldade, com enunciado, resposta do estudante e tópicos de solução (apenas após resposta), incluindo representação em contas T para facilitar a interpretação contabilística.

## Como usar

1. Abrir o ficheiro `index.html` num browser.
2. Escolher o nível: Fácil, Médio ou Difícil.
3. Navegar entre exercícios com `Anterior` e `Seguinte`.
4. Escrever a resposta do estudante.
5. Clicar em `Mostrar tópicos de solução` para ver:
   - tópicos de correção
   - timeline `t0/t1/t2`
   - contas T

## Estrutura

- `index.html`: aplicação principal (HTML, CSS e JavaScript).
- `data/`: ficheiros auxiliares (se aplicável).
- `README.txt`: notas iniciais do projeto.

## Publicação no GitHub

Comandos base:

```bash
git init
git add .
git commit -m "Primeira versão da ferramenta de apoio ao capítulo 8"
git branch -M main
git remote add origin https://github.com/SEU_UTILIZADOR/NOME_DO_REPOSITORIO.git
git push -u origin main
```

## Licença

Definir conforme a política da disciplina/instituição (ex.: MIT para reutilização aberta).
