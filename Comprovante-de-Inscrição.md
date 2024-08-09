O Comprovante de Inscrição é uma página sem acesso via menu que fica localizada no Admin do WordPress. Ele tem um estilo próprio para impressão e seu acesso é obtido através de um iframe que é chamado na função de impressão do navegador, através do script definido na função `instituicao_evento_comprovante_button()` do [/inc/instituicao.php](https://github.com/tainacan/cne/blob/main/inc/instituicao.php).

## Arquivos envolvidos
- [/inc/comprovante.php](https://github.com/tainacan/cne/blob/main/inc/comprovante.php) - A classe CNE_Comprovante_Page, responsável pela página do comprovante de inscrição;
- [/assets/css/comprovante.css](https://github.com/tainacan/cne/blob/main/assets/css/comprovante.css);

## Funções relevantes
