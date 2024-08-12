Como é comum em temas modernos do WordPress, este tema faz algumas configurações que viabilizam o uso de recursos do editor de blocos (Gutenberg) com adaptações à cenários que podem ser comuns no dia a dia de quem for criar páginas ou posts no VisiteMuseus.

## Arquivos envolvidos
- [/inc/block-bindings.php](https://github.com/tainacan/cne/blob/main/inc/block-bindings.php);
- [/inc/block-filters.php](https://github.com/tainacan/cne/blob/main/inc/block-filters.php);
- [/inc/block-styles.php](https://github.com/tainacan/cne/blob/main/inc/block-styles.php);

### /inc/block-bindings.php
Usando a recente API de "[Block Bindings](https://make.wordpress.org/core/2024/03/06/new-feature-the-block-bindings-api/)" do WordPress, este arquivo registra uma forma de se puxar dinamicamente a informação do total de itens de uma coleção a partir de um bloco qualquer como o bloco de parágrafo. Este recurso é usado nas páginas da edição do evento:
![image](https://github.com/user-attachments/assets/b17dc24d-6710-409e-a9fd-93e54c4a5ae1)

Os dados aqui são puxados dinamicamente. Até a versão 6.6 do WordPress, ainda não há uma forma de se configurar isso visualmente no Editor de Blocos, embora ele indique a presença da "amarração":
![image](https://github.com/user-attachments/assets/137acd67-2963-426d-bbfd-4c7810b79e75)

Para se editar ou criar algo assim, é preciso usar a opção do Editor de Código, disponível no canto superior direito do editor:
