# VÔLEIZIM — etapa 3

PWA pessoal para organização de rachões, com dados locais no aparelho.

## Recursos implementados
- Interface responsiva com identidade visual escura, dourada e areia.
- Cadastro, edição, exclusão, busca e filtro de até 80 atletas.
- Dados persistidos em `localStorage` (`voleizim.v1`).
- Criação de rachões nos formatos 2x2, 3x3 e 4x4.
- Seleção de até 28 participantes e configuração de 2 a 7 equipes.
- Sorteio inteligente com múltiplas distribuições candidatas, avaliando nível técnico, sexo e posições especializadas.
- Prévia das equipes, métricas por equipe, alertas de limitações, novo sorteio e troca manual entre equipes.
- Confirmação das equipes e gravação dos IDs na sessão.
- PWA com manifesto e Service Worker.

## Teste local
Execute `python -m http.server 8000` na pasta `voleizim` e abra `http://localhost:8000`.

Os dados ficam no armazenamento local do navegador. Não há backend, login, sincronização automática ou integração com OnSpace.

## Observações
- A sintaxe de `app.js` foi validada com `node --check`.
- Foram executados testes automatizados do algoritmo para cenários com participantes exatos, insuficientes, equipe única, sexo único e ausência de posições especializadas.
- O fluxo visual completo ainda precisa ser validado no navegador Android real.
- As fontes do Google Fonts são externas; em primeiro acesso sem internet, o navegador usa fontes alternativas.
