# Crafting Manager

**Projeto:** Crafting Manager (Universal Crafting Calculator)
**Objetivo:**
Um aplicativo móvel agnóstico projetado para calcular cadeias de produção e listas de materiais para jogos de sobrevivência e gerenciamento (iniciando com *Graveyard Keeper*). O sistema recebe um item complexo como entrada e destrincha toda a sua árvore de dependências, calculando exatamente a quantidade de matérias-primas brutas e quais estações de trabalho são necessárias.
**Arquitetura e Tecnologias:**
O ecossistema do projeto é dividido em três camadas principais:
 * **Pipeline de Dados (Python puro):** Scripts de extração que interagem com a API do MediaWiki (Fandom/Wiki.gg). O código raspa as páginas dos jogos, utiliza expressões regulares (Regex) para limpar os dados em formato "Wikitext" e converte tudo para arquivos JSON limpos e estruturados. Todo o ambiente e as bibliotecas são isolados e gerenciados com Poetry.
 * **Motor Lógico / Backend (FastAPI + Pydantic):** O coração da calculadora. Uma API RESTful que modela as receitas dos jogos utilizando **Teoria dos Grafos** (Grafos Direcionados Acíclicos). Por meio de um algoritmo de recursividade, o backend navega por todos os nós da receita (do item final até o recurso base minerado) e consolida a matemática.
 * **Interface do Usuário / Frontend (React Native):** O aplicativo mobile que consome os dados mastigados pela API. Seu papel é focar exclusivamente na experiência do usuário, exibindo os resultados do cálculo matemático através de fluxogramas ou listas de compras visuais e intuitivas.
**Diferencial Técnico:**
A arquitetura de dados flexível. Em vez de ser preso a um único jogo, o banco de dados e a função recursiva foram desenhados para aceitar campos opcionais (como "tempo de produção"). Isso permite que o aplicativo seja facilmente escalável no futuro para calcular o fluxo industrial de fábricas complexas.
