---
name: site-3d
description: Cria sites 3D e animações 3D para web com Three.js e GSAP. Use quando o pedido envolver site 3D, WebGL, Three.js, modelo GLB/GLTF, animação 3D, efeito no scroll ou visualizador de produto. Não use para modelagem no Blender nem para animação 2D simples em CSS.
---

# Sites e animações 3D

## Fluxo
1. Leia o projeto. Se já usa React, Vite ou Next, siga a stack (em React, use @react-three/fiber e drei). Se estiver vazio, crie com Vite + Three.js.
2. Defina assunto, objetivo e papel do 3D (fundo, produto ou história no scroll). Pergunte só o que não puder assumir.
3. Instale: `npm install three gsap`. Mantenha as versões no lockfile.
4. Monte a cena, depois as animações, depois o acabamento.
5. Verifique antes de concluir.

## Cena
- Canvas ao fundo, texto em HTML por cima
- Câmera, renderer, luz hemisférica + direcional
- Modelos com GLTFLoader; controle com OrbitControls
- Um objeto é o destaque; o resto fica discreto
- Atualize câmera e renderer no resize

## Animações
- Contínuas (girar, flutuar): `renderer.setAnimationLoop` com delta de `THREE.Clock`, nunca valor fixo por quadro
- Do modelo (.glb): `AnimationMixer`; troque de ação com `crossFadeTo`
- No scroll: GSAP + ScrollTrigger com `scrub`, animando posição da câmera e objetos
- Transições e entradas: timelines do GSAP com easing (`power2.inOut`)
- Mouse e toque: `Raycaster` para clique; interpole com `lerp` para suavizar
- Partículas e repetições: `InstancedMesh`; shaders só quando o efeito exigir
- Cada animação deve ter um motivo; evite tudo se mexendo ao mesmo tempo

## Desempenho
- `setPixelRatio(Math.min(devicePixelRatio, 2))`
- Modelos abaixo de 5 MB (comprimir com Draco ou Meshopt); texturas até 2048 px
- Pausar com a aba oculta
- Chamar `dispose()` em geometrias, materiais e texturas removidos

## Acessibilidade e falhas
- Respeitar `prefers-reduced-motion`
- Sem WebGL: fundo estático com texto legível
- Indicador de carregamento e mensagem de erro para modelos
- O 3D não pode travar a rolagem no celular

## Verificação
- `npm run build` sem erros
- Se houver navegador disponível: conferir console e tela em 380 px e no desktop
- Informar o que não foi possível testar
## Design
- Antes de codar, defina paleta (4 a 6 cores), fontes e layout com base no assunto do site
- Evite o genérico: fundo preto, neon e esfera de partículas sem motivo
- Título claro, um botão principal e texto curto em cada seção
- Alto contraste entre o texto e a cena

## Modelos 3D
- Use modelos .glb com licença que permita o uso e anote a fonte
- Centralize o modelo e ajuste escala e câmera pelo tamanho dele
- Use iluminação de ambiente (HDRI) para materiais realistas
- Sem modelo disponível, faça um objeto com geometria e avise que é provisório

## Teste visual
- Rode o site e use o Playwright para tirar prints em 380 px e 1440 px
- Tire prints no topo, no meio e no fim da rolagem
- Corrija texto cortado, objeto fora da tela e erros no console, e teste de novo

## Entrega para cliente
- Inclua título da página, descrição, favicon e imagem de compartilhamento
- Se o cliente quiser contato, use um botão de WhatsApp com o número que ele informar
- Não invente preços, depoimentos nem dados da empresa; marque o que falta preencher
- Explique em passos simples como publicar o site
