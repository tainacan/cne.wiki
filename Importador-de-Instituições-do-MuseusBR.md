O módulo "Importador de Instituições do MuseusBR" abrange uma das funcionalidades mais importantes criada para o VisiteMuseus que é a capacidade de se criar Instituições pré-preenchidas através de dados existentes no [Cadastro Nacional de Museus (aka MuseusBR)](https://cadastro.museus.gov.br/). 

A funcionalidade tem uma interface frontend criada usando os componentes React mais modernos do WordPress. É a única região do código que demanda compilação, visto que os arquivos fontes React estão em [/museusbr-fetcher/src](https://github.com/tainacan/cne/blob/main/museusbr-fetcher/src) mas o Javascript utilizando mesmo está em [/museusbr-fetcher/build](https://github.com/tainacan/cne/blob/main/museusbr-fetcher/build).

A lógica de criação dos itens no banco em si permanece em PHP. **Toda esta funcionalidade depende fortemente dos IDs de metadado existentes tanto no VisiteMuseus quanto no MuseusBR, inclusive da URL da API do MuseusBR, que está _hardcoded_ no código.**

## Arquivos envolvidos
- [/museusbr-fetcher/museusbr-fetcher.php](https://github.com/tainacan/cne/blob/main/museusbr-fetcher/museusbr-fetcher.php);
- [/museusbr-fetcher/src/index.js](https://github.com/tainacan/cne/blob/main/museusbr-fetcher/src/index.js);
- [/museusbr-fetcher/src/index.scss](https://github.com/tainacan/cne/blob/main/museusbr-fetcher/src/index.scss);