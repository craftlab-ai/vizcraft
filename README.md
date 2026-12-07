# VizCraft

Skill em português brasileiro para transformar uma ideia em um mundo 3D interativo que possa ser aberto no navegador. A entrega padrão é um projeto web executável, não apenas uma descrição ou uma imagem.

## O que ela faz

- Planeja uma cena com identidade visual, composição e escala legível.
- Constrói geometria, luz, materiais, atmosfera e movimento em Three.js.
- Inclui exploração por mouse/toque, objetos clicáveis e controles acessíveis.
- Testa a cena em navegador, corrige problemas visíveis e entrega arquivos e captura.

## Começar

1. Instale a skill copiando `SKILL.md` para a pasta de skills do seu agente.
2. Peça uma cena, por exemplo: "Cria uma vila de fantasia explorável ao entardecer."
3. O agente deve entregar um diretório com `index.html`, instruções para executar e uma captura real da cena.

A receita inicial em `examples/vila-fantasia/` é um protótipo web que carrega Three.js 0.187.0 e OrbitControls de uma versão fixada do jsDelivr. É necessário acesso à internet quando a biblioteca não está em cache. Sirva o diretório com um servidor local (`python -m http.server`) e abra o endereço indicado no terminal.

## O que diferencia a entrega

A cena começa com um enquadramento composto, objetos com formas distintas e iluminação intencional. O visitante pode orbitar, aproximar, selecionar pontos de interesse e alternar controles de ambiente. Um painel curto explica os controles. A imagem final é capturada do navegador após testar a interação.

## Limites honestos

A qualidade depende do ambiente e dos recursos disponíveis. Se o agente não puder executar um navegador, deve dizer que a validação visual não foi feita. Para modelos científicos ou históricos, fatos precisam de fonte; detalhes decorativos não são evidência. Não copie mapas, personagens ou assets protegidos.

## Estrutura

- `SKILL.md`: instruções de produção e verificação.
- `examples/vila-fantasia/`: exemplo interativo que demonstra o fluxo.
- `examples/vila-fantasia/README.md`: como abrir e o que testar.

Inspirada em criadores de mundos 3D, incluindo a referência explorável compartilhada pelo autor. Código e texto próprios.
