## Arquivos envolvidos
- [/inc/gestor-tweaks.php](https://github.com/tainacan/cne/blob/main/inc/gestor-tweaks.php);
- [/admin.css](https://github.com/tainacan/cne/blob/main/admin.css);
- [/admin.js](https://github.com/tainacan/cne/blob/main/admin.js);
- [/assets/css/icons-tweaks.css](https://github.com/tainacan/cne/blob/main/assets/css/icons-tweaks.css);
- [/assets/css/gestor-admin.css](https://github.com/tainacan/cne/blob/main/assets/css/gestor-admin.css);

## Funções relevantes

### `cne_pre_get_posts_admin()`
Usa da _action_ `pre_get_posts` para não mostrar instituições que não foram criadas pelo usuário atual se ele for Gestor. Por padrão o WordPress lista todos os posts, removendo apenas os links de edição quando o usuário não pode editar. Aqui queremos deixar a interface mais simples portanto filtramos os posts para nem serem mostrados no admin caso o usuário não posssa editar;

### `cne_instituicoes_login_redirect()` e `cne_instituicoes_modal_login_redirect()`
Usando respectivamente os filtros `login_redirect` e `blocksy:account:modal:login:redirect_to`, redireciona o usuário após o login para a página de gestão das instituições;

### `cne_custom_body_class`
Usando o filtro `admin_body_class` adiciona a importante classe `user-is-gestor` ao `<body>` do admin para que no [/assets/css/gestor-admin.css](https://github.com/tainacan/cne/blob/main/assets/css/gestor-admin.css) possa se estilizar o admin condicionado ao tipo de usuário atual;
