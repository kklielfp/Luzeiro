# Luzeiro Desktop 1.0.0

Primeira edição oficial para PC · Linux amd64 · Debian 13 e derivados compatíveis

**[Android · plataforma principal](https://github.com/kklielfp/Luzeiro/tree/Android)** · [Visão geral](https://github.com/kklielfp/Luzeiro)

O Luzeiro reúne a previsão por hora, a imagem GOES-East e a posição dos alvos do Zenith Watch. Selecione um dos 22 objetos do catálogo para abrir a carta celeste. Clique em **Ampliar alvo** para ver a ilustração.

## Distribuição

O instalador desta edição está em distribuição privada. Esta branch contém a documentação do PC.

## Uso

Após instalar o pacote, abra **Luzeiro** pelo menu de aplicativos ou execute `luzeiro`. O modo padrão usa o Chromium, Google Chrome ou Brave instalado. A atualização da alfa usa o mesmo caminho de aplicativo. Favoritos e coordenadas ficam no perfil do navegador escolhido.

Para testar o modo experimental, instale `libwebkit2gtk-4.1-0` e execute `luzeiro --webkit`. Ele usa dados locais separados e permite selecionar o JSON da previsão para copiar. A interface gráfica desse modo ainda precisa de validação no notebook.

## Memória

Execute um teste por vez, com a janela aberta por cinco minutos e o mesmo estado de carregamento do satélite.

```bash
luzeiro --medir chromium
luzeiro --medir webkit
```

Cada execução abre um perfil temporário e soma o PSS dos processos descendentes. Feche a janela ao final. Descarte leituras incompletas. A meta de até 200 MiB em repouso ainda não foi confirmada.

## Dados e limites

A área de observação é Fortaleza e arredores, com localização manual e horário UTC−3. O [Open-Meteo](https://open-meteo.com/) recebe o ponto para estimar a cobertura de nuvens ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). A NASA GIBS recebe a região da imagem GOES-East. Confira o atraso da imagem separadamente. A previsão em cache vale por até 30 minutos.

A carta usa Astronomy Engine e o catálogo [Zenith Watch](https://github.com/kklielfp/zenith-watch). Sem previsão recente, a classificação é astronômica. As ilustrações são artísticas e sem escala. Bússola e nível permanecem no Android.
