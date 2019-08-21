Nessa página está uma lista de todos os repositórios que foram criados para desenvolver o projeto Outra 33 Bienal de São Paulo com uma breve descrição de cada um.

## bienal_alt
Site do projeto Outra 33 Bienal de São Paulo implementado em Python e Django. Uma aplicação web simples e no formato de blog para organizar e catalogar as diversas ações do projeto e seus conteúdos. Além disso, é o repositório central do projeto.

Acesse o [repositório aqui](https://github.com/outra-bienal/bienal_alt)

## bienal-art-analyser
Plataforma para fazer a análise das imagens utilizadas pelas ações dos Registros decodificados. É uma aplicação Python e Django com um banco de dados simples que organiza imagens a serem analisadas em suas respectivas coleções. Os serviços de análise de imagem suportados hoje são: [IBM Watson Visual Recognition](https://www.ibm.com/watson/services/visual-recognition/), [Amazon Rekognition](https://aws.amazon.com/pt/rekognition/), [Google Vision API](https://cloud.google.com/vision/), [Azure Computer Vision](https://azure.microsoft.com/pt-br/services/cognitive-services/computer-vision/), [Deep AI](https://www.deeplearning.ai/), [Clarifai](https://clarifai.com/) e [Darknet YOLO](https://pjreddie.com/darknet/yolo/). Além disso, o serviço expõe o resultados das análises via uma API simples.

Acesse o [repositório aqui](https://github.com/outra-bienal/bienal-art-analyser)

## bienal-art-decoder
Aplicação frontend que consome a API do bienal-art-analyser. Accesse o [repositório aqui](https://github.com/outra-bienal/biennal-art-decoder)

## bienal-cli
Cliente Python para a API exposta pelo serviço `bienal-art-analyser`. Acesse o [repositório aqui](https://github.com/outra-bienal/bienal-cli)

## noise-bot
Robô para o Twitter implementado em Python em [@outra33bienal](https://twitter.com/outra33bienal). A inteligência do robô foi treinada utilizando [char-rnnh](https://github.com/karpathy/char-rnn) sendo alimentada com textos dos catálogos de edições anteriores da Bienal. Acesse o [respositório aqui](https://github.com/outra-bienal/noise-bot).

## bienal-toolbox
Um repositório para organizar uma série de scripts Python que foram criados para realizar tarefas diversas como, por exemplo, rodar detecções nas imagens utilizando o YOLO.

Acesse o [repositório aqui](https://github.com/outra-bienal/bienal-toolbox)

### Forks

Além dos repositórios criados, tivemos que fazer forks de alguns outros projetos que estávamos utilizando para fazer com que eles se adaptassem às nossas necessidades. Os projetos que criamos novas versões são:

- [Darknet](https://github.com/outra-bienal/darknet) - fork para analisar múltiplas imagens em uma só rodada;
- [Detectron](https://github.com/outra-bienal/detectron) - fork para customizar o PDF gerado como saída;
- [wcag-contrast-ratio](https://github.com/outra-bienal/wcag-contrast-ratio) - fork para adicionar uma nova funcionalidade (PR aberto [aqui](https://github.com/gsnedders/wcag-contrast-ratio/pull/4));
- [Video-Caption-with-Neuraltalk2](https://github.com/outra-bienal/Video-Caption-with-Neuraltalk2) - fork para gerar as legendas para os Percursos Verborrágicos