## Arquivos envolvidos
- [/inc/admin-tweaks.php](https://github.com/tainacan/cne/blob/main/inc/admin-tweaks.php);
- [/admin.css](https://github.com/tainacan/cne/blob/main/admin.css);
- [/admin.js](https://github.com/tainacan/cne/blob/main/admin.js);
- [/assets/css/icons-tweaks.css](https://github.com/tainacan/cne/blob/main/assets/css/icons-tweaks.css);
- [/assets/css/gestor-admin.css](https://github.com/tainacan/cne/blob/main/assets/css/gestor-admin.css);

## Funções relevantes

### `cne_admin_enqueue_styles()`
- É a função do tema responsável por carregar todos os estilos necessários na parte administrativa. Em conjunto com as configurações feitas com o plugin Branda, o [/admin.css](https://github.com/tainacan/cne/blob/main/admin.css) é responsável por aproximar o painel Administrativo do WordPress da identidade visual do VisiteMuseus;
- Alguns estilos e scripts são carregados somente para o cenário em que o usuário é Gestor de Eventos:
  - [/admin.js](https://github.com/tainacan/cne/blob/main/admin.js): Este é o script que usa os hooks do Tainacan para modificar o formulário de edição de itens do Tainacan. As alterações feitas aqui são:
    - A mudança do redirecionamento de página quando o formulário é concluído na função `getTainacanItemEditionRedirect()`;
    - A inserção do cabeçalho customizado do formulário, com títulos e indicação de status na função `tainacanItemEditionItemLoaded()`;
    - A troca de diversos rótulos usados no Tainacan para usar as terminologias "Instituição" e "Atividade" no lugar de "Item" também na função `tainacanItemEditionItemLoaded()`;
    - A adição de uma Seção de Metadados virtual que representa a área de mídias e a customização das seções de metadado colocando índices antes de cada uma na função `tainacanItemEditionItemMetadataLoaded()`;
    - A remoção do status "Rascunho" das opções de status na função `tainacanRemoveDraftFromStatus()`;
  - [/assets/css/icons-tweaks.css](https://github.com/tainacan/cne/blob/main/assets/css/icons-tweaks.css): esta folha de estilo altera alguns ícones do Tainacan como os de status por ícones da identidade visual do VisiteMuseus;
  - [/assets/css/gestor-admin.css](https://github.com/tainacan/cne/blob/main/assets/css/gestor-admin.css): com esta folha de estilo vários elementos são simplificados, deixados maiores ou reposicionados quando o usuário é Gestor de Eventos nas páginas internas do Admin. Se tratando dos campos de entrada dos formulários, a estilização deles está fortemente dependente dos IDs dos metadados, como por exemplo, fazer o campo de estados ter mais colunas do que taxonomias geralmente tem. Isso significa que quaisquer alterações na modelagem demandam ajustes neste arquivo;

### `cne_manage_collections_table_columns`
Usando _actions_ padrão do WordPress, esta função edita as colunas presentes nas tabelas padrão do WordPress que listam Instituições ou Atividades. É nela por exemplo que são adicionados os botões de "Cadastrar nova atividade" na lista de Instituições;

### Outras funções
