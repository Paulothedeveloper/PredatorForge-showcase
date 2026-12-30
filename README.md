<div align="center">

<img src="assets/icone.svg" alt="PredatorForge" width="96" />

# PredatorForge

**Controle térmico, ventoinhas, iluminação 4 zonas e Overlay de FPS para notebooks Acer Predator, sem peso em segundo plano**

[Conhecer](https://paulocodex.com/predatorforge) · [Baixar grátis](https://github.com/Paulothedeveloper/PredatorForge-showcase/releases/latest) · [Ver todos os projetos](https://paulocodex.com/projetos) · [Contato](mailto:contato@paulocodex.com)

<img src="assets/hero-banner.svg" alt="PredatorForge — Controle nativo para Acer Predator" width="880" />

<br/><br/>

<img src="assets/tela.png" alt="Painel principal do PredatorForge com perfis térmicos, temperatura de CPU e GPU, ventoinhas e gráfico ao vivo" width="880" />

</div>

O PredatorForge substitui o software pesado de fábrica por um aplicativo nativo em Windows 11 que fala direto com o hardware Acer WMI. Troque o modo de desempenho pelo teclado ou pelo botão físico Predator, ajuste curvas de ventoinha com histerese, personalize as 4 zonas do teclado com prévia fiel e acompanhe FPS dentro dos jogos sem injeção de DLL.

_Telas reais da versão atual (`v2.8.1`). Nenhum código-fonte ou dado pessoal é exposto nesta vitrine._

| | |
|---|---|
| **O que é** | Centro de controle nativo e leve para notebooks Acer Predator no Windows 11. |
| **O que faz** | Controla perfis térmicos, curvas de ventoinha, iluminação RGB de 4 zonas, sensores ao vivo, Auto-Hz da tela, CPU Boost e Overlay de FPS. |
| **Para que serve** | Substituir a suíte pesada de fábrica por um painel rápido, sem serviços sobrando e com monitoramento seguro dentro dos jogos. |
| **Situação** | Grátis · Download disponível em Releases |

## Funções

- **Perfis térmicos e botão físico:** alterne entre Silencioso, Equilibrado, Desempenho e Turbo pelo painel, por atalhos globais configuráveis ou direto pelo botão físico Predator/Modo do notebook.
- **Ventoinhas com curva mista e histerese:** crie curvas personalizadas usando o maior sensor entre CPU e GPU, com histerese de 0 a 8 °C para evitar ruído intermitente.
- **Iluminação 4 zonas 1:1:** 149 efeitos compatíveis com teclado de 4 zonas (incluindo animações exclusivas, modos reativos a áudio/teclas e automações por aplicativo), com prévia na tela idêntica aos LEDs físicos.
- **Sensores estilo HWMonitor sem travar:** leitura completa de temperaturas, cargas, clocks, voltagens e ventoinhas com Mín/Máx, pausa e exportação CSV.
- **Overlay Gamer de FPS seguro para anti-cheat:** mede FPS, 1% Low, frametime com gráfico ao vivo, CPU, GPU, RAM, ventoinhas e Ping via ETW do Windows (zero injeção de DLL), com 4 cantos em 1 clique, Click-Through e gravação de benchmark em CSV.
- **Auto-Hz da tela e CPU Boost:** reduz automaticamente a taxa da tela na bateria (ex.: 165 Hz para 60 Hz) e controla o modo de Turbo Boost pelo plano de energia nativo do Windows.
- **6 idiomas e abertura direta:** português (BR), inglês, espanhol, francês, alemão e chinês simplificado, com tutorial guiado na primeira abertura.

## Telas reais do aplicativo

<div align="center">

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/iluminacao.png" alt="Tela de Iluminação 4 Zonas com teclado ABNT2 ao vivo e catálogo de 149 efeitos" width="100%"/><br/>
      <sub><b>Iluminação 4 Zonas (1:1)</b> · Prévia ao vivo idêntica aos LEDs físicos</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/ventoinhas.png" alt="Tela de Ventoinhas com curva mista e histerese" width="100%"/><br/>
      <sub><b>Ventoinhas & Curvas</b> · Sensor misto (CPU/GPU) + Histerese</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/sensores.png" alt="Tela de Sensores ao vivo estilo HWMonitor" width="100%"/><br/>
      <sub><b>Sensores ao Vivo</b> · Árvore completa com Mín/Máx e CSV</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/ajustes.png" alt="Tela de Ajustes com Overlay Gamer, atalhos globais, botão físico, Auto-Hz e CPU Boost" width="100%"/><br/>
      <sub><b>Ajustes, Overlay & Atalhos</b> · Customização total e botão físico Predator</sub>
    </td>
  </tr>
</table>

</div>

## Instalação e Dependências

1. Instale a dependência oficial da Microsoft: **[.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)** (caso ainda não tenha no Windows).
2. Baixe o instalador oficial **`PredatorForge-Setup-v2.8.1.exe`** (ou o pacote portátil **`PredatorForge-v2.8.1-win-x64.zip`**) na aba **[Releases](https://github.com/Paulothedeveloper/PredatorForge-showcase/releases/latest)**.
3. Execute **`PredatorForge-Setup-v2.8.1.exe`**: o assistente instala automaticamente, configura o atalho sem UAC no Menu Iniciar/Área de Trabalho e abre o aplicativo.

**Requisitos:** Windows 11 de 64 bits. Controle térmico e de teclado projetados para notebooks Acer Predator com interface Acer WMI (em outros PCs Windows, funciona em modo Monitor com Sensores, Bateria e Overlay de FPS).

## Dúvidas

**O Overlay de FPS pode causar banimento em jogos competitivos?**  
Não. O PredatorForge não injeta DLL nem modifica arquivos do jogo. Ele lê a telemetria oficial de quadros do Windows (`Microsoft-Windows-DXGI` ETW) e desenha uma janela independente sobreposta.

**Preciso ficar aceitando permissão de administrador toda vez que abro?**  
Não. O instalador configura uma tarefa oficial do Windows para abrir o aplicativo já elevado pelo Menu Iniciar e na inicialização do sistema.

**Tem alguma ligação oficial com a Acer?**  
Não. É um projeto independente feito pela Paulocodex. Acer e Predator são marcas de seus respectivos donos.

## Contato

contato@paulocodex.com

Esta é a página de apresentação. O código do produto é fechado. Veja os outros projetos em [paulocodex.com/projetos](https://paulocodex.com/projetos).
