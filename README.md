<p align="center"><img src="assets/banner.png" alt="PredatorForge: controle térmico, ventoinhas e iluminação para notebooks Acer Predator." width="100%"></p>

<p align="center"><img src="assets/banner-motion.gif" alt="Animação: uma caixa de seleção desenha as alças em volta de CONTROLE e um cursor azul aponta para ela." width="100%"></p>

# PredatorForge

**controle térmico, ventoinhas e iluminação para notebooks Acer Predator.** Substitui o software pesado de fábrica por um painel nativo e leve para Windows 11: perfis térmicos, curvas de ventoinha, iluminação de 4 zonas, sensores ao vivo e Overlay de FPS.

Este repositório é uma **vitrine aberta**: capturas reais da interface e a descrição dos recursos. Não tem código-fonte do app.

- Baixar grátis (v2.8.0): <https://github.com/Paulothedeveloper/PredatorForge-showcase/releases/latest>
- Site: <https://paulocodex.com/predatorforge>
- Página: <https://paulothedeveloper.github.io/PredatorForge-showcase/>

## Telas

Capturas reais do app. Algumas vêm da versão 2.6.0 e outras da 2.8.0 (o número aparece no canto da tela); a interface atual pode ter pequenas diferenças.

**Painel com temperaturas e histórico**

<img src="assets/capturas/01-painel.jpg" width="640" alt="Painel do PredatorForge com temperatura e carga de CPU e GPU, perfil ativo e gráfico de histórico">

**Ventoinhas e curva com histerese**

<img src="assets/capturas/02-ventoinhas.jpg" width="640" alt="Tela de ventoinhas do PredatorForge com perfis térmicos e curva personalizável">

**Iluminação do teclado em 4 zonas**

<img src="assets/capturas/03-iluminacao.jpg" width="640" alt="Tela de iluminação do PredatorForge com teclado ABNT2, cores e catálogo de efeitos">

**Sensores ao vivo com mín e máx**

<img src="assets/capturas/04-sensores.jpg" width="640" alt="Tela de sensores do PredatorForge com CPU e GPU, valores atuais, mínimo e máximo">

**Ajustes e Overlay de FPS**

<img src="assets/capturas/05-ajustes-overlay.jpg" width="640" alt="Tela de ajustes do PredatorForge com Overlay Gamer de FPS e atalhos globais">

## Grátis

O PredatorForge é **gratuito** e sem cadastro.

1. Instale o [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
2. Baixe `PredatorForge-v2.8.0-win-x64.zip` na aba [Releases](https://github.com/Paulothedeveloper/PredatorForge-showcase/releases/latest) e confira o `SHA256SUMS.txt`.
3. Extraia e abra `PredatorForge.exe`.

Requisito: Windows 11, 64 bits. O controle térmico e de teclado é pensado para notebooks Acer Predator com Acer WMI; em outros PCs funciona em modo monitor.

## Recursos

- **Perfis térmicos:** Alterne entre Silencioso, Equilibrado, Performance, Turbo e Eco pelo painel, por atalhos globais ou pelo botão físico.
- **Ventoinhas com histerese:** Curva usando o maior sensor entre CPU e GPU, com histerese ajustável para evitar ruído intermitente.
- **Iluminação 4 zonas:** Mais de 140 efeitos para teclado de 4 zonas, com prévia na tela e automações por aplicativo.
- **Sensores ao vivo:** Temperaturas, cargas, clocks e potência com mínimo e máximo, pausa e exportação em CSV.
- **Overlay de FPS:** FPS, 1% Low e frametime via ETW do Windows, sem injeção de DLL, com posição em 4 cantos e click-through.
- **Auto-Hz e CPU Boost:** Reduz a taxa da tela na bateria e controla o Turbo Boost pelo plano de energia do Windows.

## Privacidade

Roda localmente, sem conta e sem anúncios. O Overlay de FPS lê a telemetria de quadros do Windows (ETW), sem injetar DLL. Projeto independente, sem ligação oficial com a Acer.

## Sobre as imagens

- Capturas reais do app, com versões 2.6.0 e 2.8.0 visíveis no canto da tela.
- O modelo de notebook mostrado é o de teste.
- Identidade visual da vitrine: PauloCodex. A fonte Alça e o logo pertencem ao kit da marca PauloCodex (uso só nesta vitrine); a fonte Onest é OFL (`docs/fonts/OFL.txt`).

---

## English

**PredatorForge** is a lightweight, free Windows 11 app for Acer Predator laptops: thermal profiles, fan curves with hysteresis, 4-zone keyboard lighting, live sensors and an FPS overlay (ETW, no DLL injection). Version 2.8.0, requires the .NET 8 Desktop Runtime. Independent project, not affiliated with Acer.

- Free. Closed-source: this public repo is only the showcase and the Releases tab.
- Page: <https://paulothedeveloper.github.io/PredatorForge-showcase/>
- Contact: contato@paulocodex.com
