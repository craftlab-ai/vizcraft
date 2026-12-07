# Vila Fantasia: Bosque das Lanternas

Protótipo 3D interativo em Three.js, feito para demonstrar o resultado que a skill VizCraft deve orientar.

## Abrir

O exemplo usa Three.js 0.187.0 com versão fixada via jsDelivr; é necessário acesso à internet para carregar a biblioteca. Recomendado:

```bash
cd examples/vila-fantasia
python -m http.server 8000
```

Acesse `http://localhost:8000`. Depois da instalação local, a cena não depende de serviços externos.

## Controles

- Arraste para orbitar, use a roda do mouse para zoom.
- Clique/toque em um fragmento dourado para coletá-lo.
- Use `E` ou o botão para coletar o fragmento mais próximo.
- Escolha Bosque, Cidade Neon ou Ilha Suspensa para trocar de bioma.
- Use passeio guiado para visitar os marcos, Lua para alternar a iluminação e mira para recentralizar.

## Checklist do exemplo

- [x] Cada bioma muda céu, ambiente, terreno, marcos e posição inicial da câmera.
- [x] Orbitar e zoom são fornecidos por Three.js OrbitControls; botões são tocáveis em tela estreita.
- [x] Coleta próxima aumenta o progresso uma vez por fragmento. Clique direto nos marcos também atualiza a ficha.
- [x] Progresso e XP avançam juntos; reiniciar zera o progresso atual.
- [x] Passeio guiado percorre pontos; reinício restaura a coleta do bioma atual.
- [x] Fluxos de interação validados no navegador em desktop e mobile; console sem erros após adicionar o favicon e corrigir os caminhos de importação.

A captura deve ser feita diretamente no navegador depois da verificação visual; não use uma imagem gerada ou uma prévia do código como prova.
