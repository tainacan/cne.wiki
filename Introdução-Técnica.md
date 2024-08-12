O tema foi desenvolvido como tema filho do Blocksy e faz uso de funções tanto do Blocksy quanto do plugin Tainacan.

O projeto tem dependências fortes necessárias para seu funcionamento adequado, que são listadas a seguir:
- Tema pai [Blocksy](https://wordpress.org/themes/blocksy/);
- Plugin [Tainacan](https://wordpress.org/plugins/tainacan/);
- Plugin de [Integração do Tainacan ao Blocksy](https://wordpress.org/plugins/tainacan-blocksy/);
- Plugin de [Registro de Usuários](https://wordpress.org/plugins/user-registration/);
- Plugin de Customização do Admin [Branda](https://wordpress.org/plugins/branda-white-labeling);
- Plugin de [Bloco de Carrossel](https://wordpress.org/plugins/carousel-block) utilizado na página inicial;
- Plugin de [Customização de funções de usuários](https://wordpress.org/plugins/plugin-information&plugin=user-role-editor);

No código, as funções e classes são quase sempre pré-fixadas pela sigla `cne`, dado ao antigo nome do projeto "Cadastro Nacional de Eventos".

**O código tem alta dependência de IDs existentes no sistema**. Alguns destes foram parametrizados para serem facilmente alterados. Os que tiveram esta importância podem ser encontrados no arquivo [`/inc/utils.php`](https://github.com/tainacan/cne/blob/main/inc/utils.php). Neste arquivo também estão funções utilitárias usadas em diversos contextos, como por exemplo:
- `cne_user_is_gestor()` - Esta checa se usuário atualmente logado é da função "Gestor de Eventos";
- `cne_get_instituicoes_collection_id()` - Obtém o ID da coleção de instituições;
- `cne_get_atividades()` - Obtém uma lista de atividades, podendo ser filtrada pela instituição relacionada, por autores, etc;

Estes campos parametrizados podem ser alterados diretamente no código mas também são configuráveis via Menu Personalizar, graças ao código presente em [`/inc/customizer.php`](https://github.com/tainacan/cne/blob/main/inc/customizer.php). Segue uma captura de tela destas opções:

![image](https://github.com/user-attachments/assets/1ef01d0c-e579-42c9-88b2-7a15b41ef1be)

Conheça em mais detalhes a seguir a lógica por trás das outras funcionalidades implementadas:
- Visão Pública
  - [Modificações gerais do tema](Modificações-gerais-do-tema);
  - [Página Pública da Instituição](Página-Pública-da-Instituição);
  - [Página Pública das Atividades de Eventos](Página-Pública-das-Atividades-de-Eventos);
  - [Modos de Visualização das Listas de Instituições e Eventos](Modos-de-Visualização-das-Listas-de-Instituições-e-Eventos);
- Parte Administrativa
  - [Customizações gerais no Admin do WordPress e Tainacan](Customizações-gerais-no-Admin-do-WordPress-e-Tainacan); 
  - [Acesso e Visualização do Gestor de Eventos](Acesso-e-Visualização-do-Gestor-de-Eventos);
  - [Página da Instituição no Admin](Página-da-Instituição-no-Admin);
  - [Auto-preenchimento das Atividades a partir da Instituição](Auto‐preenchimento-das-Atividades-a-partir-da-Instituição);
  - [Comprovante de Inscrição](Comprovante-de-Inscrição);
  - [Importador de Instituições do MuseusBR](Importador-de-Instituições-do-MuseusBR);
  - [Utilitários do Editor de Blocos](Utilitários-do-Editor-de-Blocos);
