CART SURFER MOBILE — PWA PARA IPHONE
====================================

Este pacote transforma o SWF CartSurfer.swf enviado pelo usuário em uma aplicação web instalável (PWA). Não precisa de Mac, Xcode ou App Store.

COMO COLOCAR ONLINE (GitHub Pages)
1. Entre em https://github.com e crie um repositório público chamado cart-surfer-mobile.
2. Envie TODOS os arquivos e pastas deste ZIP para a raiz do repositório (index.html, CartSurfer.swf, manifest.webmanifest, service-worker.js e icons/).
3. No repositório, abra Settings > Pages.
4. Em Build and deployment, escolha Deploy from a branch; selecione main e /(root); clique Save.
5. Aguarde o GitHub publicar. O endereço será https://SEU-USUARIO.github.io/cart-surfer-mobile/.
6. Abra esse endereço no Safari do iPhone.
7. Toque em Compartilhar (quadrado com seta para cima) > Adicionar à Tela de Início > Adicionar.
8. Abra o ícone Cart Surfer na tela inicial e vire o iPhone na horizontal.

CONTROLES
- Setas virtuais: direcional.
- A: Space (pulo/ação, conforme o jogo).
- B: Shift (manobra/ação, conforme o jogo).
- Gamepad: tenta ler o controle pela Gamepad API do navegador. O D3 precisa ser exposto pelo iOS/Safari como gamepad padrão; controles que se apresentam como teclado ou HID podem não aparecer na API.

LIMITAÇÕES IMPORTANTES
- O Ruffle é carregado de https://unpkg.com; é necessária internet para carregar o emulador na primeira abertura e em recargas sem cache.
- O SWF está incluído, mas a compatibilidade do Cart Surfer específico com Ruffle ainda precisa ser testada no iPhone. SWF/Flash não é suportado nativamente pelo iOS.
- A Gamepad API tem suporte variável no Safari/iOS e o iOS pode não expor controles Bluetooth genéricos. Se o D3 não aparecer, podemos precisar de outro método de conexão ou um app nativo.
- O modo PWA instala um atalho em tela cheia, não um IPA distribuído pela App Store.
