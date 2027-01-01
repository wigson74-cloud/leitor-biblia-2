# Leitor de Bíblia — app Electron para Windows

Leitor de Bíblia para módulos `.SQLite3` do MyBible: até quatro janelas lado
a lado, comentários, pesquisa por livro e cópia formatada de versículos.

## Como gerar o .exe (só na primeira vez, pelo GitHub)

1. Cria um repositório no GitHub (por exemplo, `leitor-biblia`).
2. Sobe o conteúdo desta pasta no repositório: `index.html`, `main.js`,
   `package.json`, `.gitignore` e a pasta `.github`.
3. Dá o push na branch `main`. O GitHub Actions compila sozinho no Windows.
4. Quando a build terminar, abre a aba **Actions**, clica na execução e baixa
   o artefato **Leitor-de-Biblia-Windows**. Dentro dele estão:
   - o instalador (`Leitor de Bíblia Setup 1.0.0.exe`)
   - o portátil (`Leitor de Bíblia 1.0.0.exe`, roda sem instalar)

## Rodar no PC (opcional, pra testar antes)

Com o Node.js instalado: `npm install` e depois `npm start`.

## Observações

- O app puxa a fonte (Source Serif 4) e o sql.js da internet; sem internet a
  fonte cai para Georgia, que já é a reserva do próprio HTML.
- Os módulos `.SQLite3` são abertos pelo botão "Adicionar módulos" e ficam
  guardados no próprio app (IndexedDB), então não precisa abrir de novo
  toda vez.
- Para uma próxima versão, é só mudar o número em `version` no
  `package.json` e dar push de novo.
