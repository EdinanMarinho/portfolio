# Portfólio — Edinan Marinho

Site estático (HTML + CSS puro) publicado em https://projetos.edinanmarinho.com.br

```
site/
├── index.html                 ← a página inteira
└── assets/
    └── edinan-marinho.jpg     ← foto do topo
```

## Como adicionar um novo projeto (ex.: Databricks)

1. Abra `index.html` no VS Code e procure por `Projeto 04`.
2. Copie o bloco `<article ...> ... </article>` inteiro desse projeto.
3. Cole logo abaixo do último `</article>` (antes do `</div>` que fecha a grade).
4. Troque:
   - `Projeto 04` → `Projeto 05`
   - o título `<h3>`
   - a descrição `<p>`
   - as tags (`Python`, `Machine Learning` → `Databricks`, `PySpark`, `Delta Lake`…)
   - os links `href="..."` (GitHub, dashboard, notebook)
5. Salve, faça commit e push:

```bash
git add .
git commit -m "Adiciona projeto Databricks"
git push
```

Se o deploy automático estiver ligado na Hostinger, o site atualiza sozinho em alguns segundos.
