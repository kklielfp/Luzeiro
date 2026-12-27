# Luzeiro Desktop 1.1.0

Edição para PC · Linux amd64 · Debian 13 e derivados compatíveis

**[Android · plataforma principal](https://github.com/kklielfp/Luzeiro/tree/Android)** · [Visão geral](https://github.com/kklielfp/Luzeiro)

O Luzeiro reúne a previsão por hora, a imagem GOES-East e a posição dos alvos do Zenith Watch. 

O **Catálogo** reúne 26 alvos. A linha do tempo indica quando a Lua, o Sol e os sete planetas ficam acima do horizonte entre 16h e 8h, em UTC−3. Selecione um horário para consultar o mapa ou ampliar a ilustração.

**Minhas fotos** importa JPEG, PNG e WebP para álbuns locais. A Lua tem as categorias Normal, Mineral, Eclipse Lunar e Eclipse Solar. Mantenha os originais. Os dados dependem do perfil usado e não são sincronizados.

## Distribuição

**[Baixar Luzeiro Desktop 1.1.0 para Linux amd64](./deb/Luzeiro-Desktop-1.1.0-amd64.deb?raw=true)** · [SHA-256](./SHA256SUMS)

No diretório do download, execute

```bash
echo '1394854a24610f1c63d99c490048a1539ebf8a2a1589ae30262c56dcc4571e16  Luzeiro-Desktop-1.1.0-amd64.deb' | sha256sum -c - && sudo apt install ./Luzeiro-Desktop-1.1.0-amd64.deb
```

O pacote estável pode coexistir com o Unstable. Foco e OnStep continuam exclusivos da edição experimental privada.

## Uso

Após instalar o pacote, abra **Luzeiro** pelo menu de aplicativos ou execute `luzeiro`. O WebKitGTK é o motor padrão e sua biblioteca é uma dependência do pacote. Para copiar os dados da previsão, use **Ver resposta JSON**.

Use `luzeiro --chromium` para abrir com Chromium, Chrome ou Brave, se instalado. Cada motor tem seu próprio perfil. Favoritos, tema e coordenadas do navegador anterior não migram automaticamente.

## Memória

Execute um teste por vez, com a janela aberta por cinco minutos e o mesmo estado de carregamento do satélite.

```bash
luzeiro --medir          # WebKitGTK
luzeiro --medir chromium # opcional
```

Cada execução abre um perfil temporário e soma o PSS dos processos descendentes. Feche a janela ao final. Descarte leituras incompletas. A meta de até 200 MiB em repouso ainda não foi confirmada.

## Dados e limites

A área de observação é Fortaleza e arredores, com localização manual e horário UTC−3. O [Open-Meteo](https://open-meteo.com/) recebe o ponto para estimar a cobertura de nuvens ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). A NASA GIBS recebe a região da imagem GOES-East. Confira o atraso da imagem separadamente. A previsão em cache vale por até 30 minutos.

A carta usa Astronomy Engine e o catálogo [Zenith Watch](https://github.com/kklielfp/zenith-watch). Sem previsão recente, a classificação é astronômica. As ilustrações são artísticas e sem escala. Bússola e nível permanecem no Android.
