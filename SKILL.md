---
name: site-3d
description: Cria sites com elementos 3D interativos usando Three.js. Use sempre que o pedido envolver site 3D, landing page 3D, WebGL, Three.js, modelo 3D na web, animação 3D no scroll ou visualizador de produto, mesmo sem citar "3D" diretamente.
---

# Sites 3D

## Antes de codar
Defina (pergunte só o que faltar e não der para assumir):
- Assunto e objetivo do site
- O que é o 3D: fundo decorativo, produto para girar ou história no scroll
- Se há modelo pronto (.glb) ou se será feito com geometria

Sem resposta, assuma um único HTML, uma cena principal e foco em celular.

## Tecnologia
- Three.js com versão fixa, via importmap:
  `"three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js"`
  `"three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"`
- Modelos: GLTFLoader (.glb). Controle: OrbitControls.
- Animação no scroll: ler o progresso da página e interpolar câmera e objetos.

## Estrutura
1. `<canvas>` fixo ao fundo; texto em HTML normal por cima.
2. Cena, câmera, renderer, luzes (hemisférica + direcional).
3. Objeto principal: é o destaque. O resto da página fica discreto.
4. Loop com `renderer.setAnimationLoop`, usando delta de tempo.
5. Resize atualizando câmera e renderer.

## Desempenho (obrigatório)
- `setPixelRatio(Math.min(devicePixelRatio, 2))`
- Modelos abaixo de 5 MB; texturas até 2048 px
- `InstancedMesh` para objetos repetidos
- Pausar quando a aba estiver oculta
- Poucas sombras e pós-processamento só se fizer diferença

## Acessibilidade e falhas
- Respeitar `prefers-reduced-motion`
- Sem WebGL: mostrar imagem ou fundo estático, mantendo o texto legível
- Mostrar carregamento e erro ao carregar modelos
- No celular, o 3D não pode travar a rolagem

## Design
- Paleta, tipografia e luz saem do assunto do site
- Evitar o padrão genérico (fundo preto, esfera de partículas, neon)

## Entrega
Verifique: abre sem erro no console, funciona em 380 px de largura, texto legível sobre a cena. Informe que arquivos .glb locais exigem servidor (`npx serve`).
