# Luzeiro

Planeje uma noite de observação no Android. Compare a previsão de nuvens com as imagens do GOES-East, escolha um alvo pelo Zenith Watch e nivele o tripé.

**[Baixar Luzeiro Zenith 3.2](./apk/Luzeiro-Zenith-3.2.apk?raw=true)** · Android 8 ou superior

**Instalação separada.** O 3.2 usa outro pacote e outro certificado. Pode manter o 3.1 instalado. Os dados não migram automaticamente.

O **Catálogo** reúne 26 alvos. A linha do tempo indica quando a Lua, o Sol e os sete planetas ficam acima do horizonte entre 16h e 8h, em UTC−3. Selecione um horário para consultar o mapa ou ampliar a ilustração.

**Minhas fotos** importa JPEG, PNG e WebP para álbuns locais. A Lua tem as categorias Normal, Mineral, Eclipse Lunar e Eclipse Solar. Mantenha os originais. Os dados dependem do perfil usado e não são sincronizados.

O Android é a plataforma principal. Acompanhe as versões na [branch Android](https://github.com/kklielfp/Luzeiro/tree/Android). 

**[Baixar Luzeiro Desktop 1.1.0 para Linux amd64 (.deb)](https://github.com/kklielfp/Luzeiro/raw/refs/heads/PC/deb/Luzeiro-Desktop-1.1.0-amd64.deb)** · Consulte [Luzeiro Desktop 1.1.0 na branch PC](https://github.com/kklielfp/Luzeiro/tree/PC).

Na aba **Céu**, toque no nome do alvo para ver o mapa e o tempo estimado de observação. A estrela fixa o alvo no topo quando ele estiver visível. Em **Esta noite**, confira o horário indicado para cada posição.

## Versões para Android

| Versão | Novidades |
| --- | --- |
| [3.2](./apk/Luzeiro-Zenith-3.2.apk?raw=true) | Catálogo, horários e galeria por alvo |
| [3.1](./apk/Luzeiro-Zenith-3.1.apk?raw=true) | Mapa por alvo, zoom ilustrado, favoritos fixados e janela de observação |
| [3.0](./apk/Luzeiro-Zenith-3.0.apk?raw=true) | Zenith Watch, bússola e nível de bolha calibrável |
| [2.0.3](./apk/Luzeiro-2.0.3.apk?raw=true) | Correção de instalação da série original |
| [2.0.2](./apk/Luzeiro-2.0.2.apk?raw=true) | Arquivo histórico com falha de instalação relatada |
| [2.0.1](./apk/Luzeiro-2.0.1.apk?raw=true) | Primeiro APK. Falha de instalação relatada |

A 3.1 atualiza a 3.0 diretamente. As versões 2.x usam outro identificador e ficam instaladas separadamente.

[Histórico de alterações](CHANGELOG.md) · [SHA-256 dos APKs](SHA256SUMS)

## Dados e limites

A cobertura de nuvens é uma estimativa do [Open-Meteo](https://open-meteo.com/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). As imagens do GOES-East via NASA GIBS têm horário próprio. Confira o atraso antes de decidir sair.

O Zenith Watch calcula posições localmente com Astronomy Engine e o catálogo [zenith-watch](https://github.com/kklielfp/zenith-watch). Sem previsão recente, a lista considera apenas as condições astronômicas.

Este repositório distribui os aplicativos e o histórico de versões. O código-fonte do Luzeiro é fechado.
