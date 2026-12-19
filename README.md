# tts-games-images

Imagens públicas dos jogos do monorepo [tts-games](https://github.com/ViniciusSabariz/tts-games), hospedadas aqui para que o Tabletop Simulator de **todos os jogadores** consiga baixá-las por URL.

> Este repositório precisa ser **público**. Os arquivos não são editados aqui: são copiados de `tts-games/games/<jogo>/published/` pelo script `tools/publish_assets.py`.

## Estrutura

```
<jogo>/
  sheet_01.png
  back.png
  ...
```

## URLs

```
https://raw.githubusercontent.com/ViniciusSabariz/tts-games-images/main/<jogo>/<arquivo>
```

Exemplo: `https://raw.githubusercontent.com/ViniciusSabariz/tts-games-images/main/_template/sheet_01.png`

## Regras

- **Sem Git LFS**: a URL raw de um arquivo LFS devolve só o ponteiro, não a imagem.
- **Não sobrescreva uma imagem já usada num jogo publicado**: o TTS guarda as imagens em cache pela URL. Gere um nome novo (ex.: `sheet_01_v2.png`).
- Prefira PNG/JPG com no máximo ~4096 px de lado.
