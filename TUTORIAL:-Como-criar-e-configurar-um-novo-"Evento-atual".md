O conceito de "Evento atual" é bastante importante no VisiteMuseus. Embora a plataforma venha a servir de repositório para todos os eventos organizados pelo Ibram a partir da 18ª Primavera de Museus, busca-se simplificar ao máximo o acesso tanto do público externo quanto dos gestores, privilegiando-se sempre a visão de qual é o Evento que está acontecendo no momento. Este título é revezado semestralmente pelas edições da Primavera dos Museus e da Semana Nacional dos Museus. 

Foi-se criada uma modelagem para que o mínimo possível de ajustes precise ser feito sempre que uma nova edição for criada e colocada como "Evento atual". Porém, existem algumas etapas que precisam ser observadas e que não puderam ser automatizadas na modelagem atual do sistema. Descrevemos aqui um passo a passo para o lançamento de uma edição de "Evento atual", que envolvem:

1. [A criação e configuração da coleção da edição do evento no Tainacan](#1-configurações-no-tainacan);
2. [A personalização das páginas e definição do evento atual no Tema](#2-configurações-no-tema);
3. [A criação e linkagem das páginas do WordPress relacionadas à edição do evento](#3-configurações-de-páginas-wordpress);

## 1. Configurações no Tainacan

### 1.1. Criação da Coleção da Edição

O primeiro passo é criar a coleção no Tainacan. Isto pode ser feito pelo caminho "Painel Administrativo do WordPress" -> "Tainacan" -> "Criar nova coleção": 
![Formulário de configuração da coleção](https://github.com/user-attachments/assets/c29d87ae-58fa-4b3b-a188-2be56184c374)

Observações gerais sobre os campos:
1. Sendo um evento recorrente, não se esqueça de colocar a edição antes do nome (por exemplo, 23ª Semana Nacional dos Museus);
2. Ao preencher a descrição da coleção, lembre-se que ela aparecerá em alguns templates que puxam os dados do evento dinamicamente, como por exemplo, abaixo do banner do evento na página administrativa da instituição:
![Página da instituição do admin](https://github.com/user-attachments/assets/4aa82391-af0e-4c2a-94ca-7b45fd2da06c)
3. Confirme que o slug da coleção inclui a edição (por exemplo `23-semana-nacional-dos-museus`);
4. No conjunto de opções "Opções da lista de itens", lembre-se que aqui você está impactando em como a lsita de itens da coleção se comportará por padrão. Então deve-se configurar:
   * Em Ordenação inicial padrão, deixe "Descendente" por "data de fim";
   * Em Modos de Visualização Disponíveis, deixe habilitado apenas o "Cartão de eventos do VisiteMuseus";
   * Em Padrão, deixe também o "Cartão de eventos do VisiteMuseus";
5. No conjunto de opções "Opções do formulário de edição de item", desabilitamos algumas opções e mudamos o rótulo de algumas áreas:
![image](https://github.com/user-attachments/assets/c40380d2-c00c-4141-875d-410359237968)
   * O tipo de documento "Texto" é desabilitado;
   * As opções dos "Recursos relacionados aos metadados" ficam todas desabilitadas, assim como a possibilidade de se habilitar os comentários;
   * O rótulo do documento principal passa a ser "Imagem principal da página da atividade ou link de vídeo";
   * O rótulo da miniatura passa a ser "Imagem menor que aparecerá na lista de atividades";
   * O rótulo de anexos passa a ser "Outras imagens que aparecerão na página da atividade";
6. O status da coleção deverá ser publicado somente quando quiserem anunciar o evento. Só é importante lembrar-se que enquanto estiver privado, somente pessoas logadas verão os dados;
7. A miniatura e imagem de cabeçalho aqui cumprem papéis diferentes. A imagem de cabeçalho deve ser definida como o banner fino horizontal que ficará na paǵina administrativa da instituição. A miniatura deve ter o mesmo conteúdo porém em uma versão quadrada que será utilizada na versão mobile da mesma página;
8. A Página de Capa deve ser a página criada para representar essa edição na lista de páginas do WordPress (mais adiante neste tutorial falamos dela);
9. A sequência de links disponível em "Opções do VisiteMuseus" também é de páginas que serão criadas mais adiante, neste caso páginas filhas da página da edição mencionada no item anterior. Estes serão os links dos botões de páginas relacionadas também disponíveis na página do admin, com exceção do botão de suporte.

### 1.2. Configure as seções de metadado
Com a coleção configurada, mudamos para aba de metadados. Os metadados estão quase todos configurados já como espera-se, visto que usamos de metadados nível repositório herdados em todas as coleções. As seções de metadado, porém, não podem exisitir em nível repositório, por isso precisamos configurar elas do zero aqui.

1. Renomeie a seção padrão "Metadados" para "Informações gerais" e apague a sua descrição;
2. Crie a seção "Endereço físico da atividade"; 
![Seção "Endereço físico da atividade"](https://github.com/user-attachments/assets/53d3edec-6921-43c8-ba01-58b62d2bff44)
    * Defina como descrição da seção a frase "Caso sua atividade seja presencial, preencha as informações sobre onde ocorrerá a atividade.";
    * Configure a descrição para aparecer abaixo do nome;
    * Habilite a opção de Seção Condicional;
    * Defina como "Regra da seção condicional" o metadado "Formato da atividade";
    * Defina como valor de "Formato da atividade" o valor "Presencial;
    * Em "Opções do Visite Museus" -> "Área da Seção", defina como "Endereço físico da atividade";
3. Crie a seção "Endereço virtual da atividade"; 
    * Defina como descrição da seção a frase "Caso sua atividade seja virtual, ofereça informações sobre onde se dará a realização da atividade em meio digital.";
    * Configure a descrição para aparecer abaixo do nome;
    * Habilite a opção de Seção Condicional;
    * Defina como "Regra da seção condicional" o metadado "Formato da atividade";
    * Defina como valor de "Formato da atividade" o valor "Virtual;
    * Em "Opções do Visite Museus" -> "Área da Seção", defina como "Endereço virtual da atividade";
4. Crie a seção "Contato"; 
    * Defina como descrição da seção a frase "Informações para contato com a instituição proponente da atividade. Inicialmente estes dados são carregados diretamente dos dados de sua instituição.";
    * Configure a descrição para aparecer abaixo do nome;
    * Em "Opções do Visite Museus" -> "Área da Seção", defina como "Contato";
5. Crie a seção "Metadados desativados";
    * Configure-a como uma seção privada (mas não a desative);
6. Edite o metadado "Título";
    * Defina como descrição do metadado o seguinte: "Título da atividade que ocorrerá no evento.";
    * Configure a descrição para aparecer abaixo do nome;
    * Defina como *placeholder* do metadado o seguinte: "Digite o nome da atividade ofertada pela instituição";
    * Defina o metadado com obrigatório;
    * Defina a quantidade máxima de caracteres como 96;
7. Edite o metadado "Descrição";
    * Defina como descrição do metadado o seguinte: "Descrição da atividade proposta pela instituição. Limite máximo de 632 caracteres.";
    * Configure a descrição para aparecer abaixo do nome;
    * Defina o metadado com obrigatório;
    * Defina a quantidade máxima de caracteres como 632;
8. Coloque os metadados em suas respectivas seções e na ordem correta:
    * Informações Gerais
        * Tipo da atividade
        * Instituição
        * Data de início
        * Data de fim
        * Horário de início
        * Horário de fim
        * Nome da atividade
        * Descrição da atividade
        * A atividade é gratuita?
        * Ingressos
        * Classificação indicativa
        * Formato da atividade
    * Endereço físico da atividade
        * Região
        * Estado
        * Cidade
        * Bairro
        * Número (endereço)
        * Endereço
        * Complemento (endereço)
        * CEP
        * Plus Code (desabilitar)
        * Geolocalização
    * Endereço virtual da atividade
        * Link de acesso
    * Contato
        * Telefone para visitante
        * E-mail institucional para contato do visitante
        * Whatsapp institucional
        * Site
    * Metadados desativados
        * E-mail institucional para que o Ibram entre em contato (desabilitar)
        * Telefone para contato institucional (desabilitar)
        * Redes sociais (desabilitar)

Ao fazer este processo, recarregue a página de tempo em tempos para confirmar que a ordenação está sendo aplicada. Lembre-se de desabilitar todos os metadados da seção de metadados desativados.

## 2. Configurações no Tema

O tema VisiteMuseus é um tema filho do Tema Blocksy, que graças ao plugin de Integração com Tainacan possui várias funcionalidades que permitem a personalização dos templates do Tainacan visualmente. Estas adaptações, porém, são feitas _por coleção_, o que significa que sendo criada uma nova coleção, é preciso repetir nesta coleção os ajustes feitos em coleções de eventos existentes. 

### 2.1. Personalizando os templates do tema para as páginas públicas

![Configurações no menu personalizar](https://github.com/user-attachments/assets/dad3b5c0-2f0a-4a14-972e-fdc37e66c77c)

#### 2.1.1 Configurações do template da Lista de Itens

No menu "Aparência" -> "Personalizar" -> scrolle até a seção "Lista de Itens de _Nome da edição e do evento_".

Certifique-se de que:

1. Em "Título de _Nome da edição e do evento_", na aba "Geral"
    1. O layout "Banner" esteja selecionado;
    2. Os elementos "Miniatura", "Caminho de navegação" e "Descrição" estejam desativados;
    3. A opção "Rótulo de categoria" do elemento "Título" esteja desativada;
    4. O alinhamento horizontal seja à esquerdda e o vertical, ao meio;
    5. A largura do contêiner esteja "Padrão";
    6. A imagem de fundo do container esteja "Nenhum(a)";
    7. A altura mínima do contêiner esteja "300px";

2. Em "Título de _Nome da edição e do evento_", na aba "Design"
    1. A fonte do título seja "40px" no desktop, "36px" no tablet, com peso 600;
    2. A cor da fonte do título seja branca (Cor 8 da paleta);
    3. A cor de fundo do contêiner seja a cor 6 da paleta;

3. Em "Controle da Busca", todas as opções devem estar desativadas, com exceção da opção "Mostrar busca simples";
4. Em "Painel de filtros", vários ajustes são necessários para se chegar ao layout dos filtros horizontais: ![Configurações do painel de filtros menu personalizar](https://github.com/user-attachments/assets/6cfa1cf8-8078-4183-b783-8b05a0815e38)
    1. O estilo do painel deve ser "Simples";
    2. A opção "Iniciar com filtros escondidos" deve estar desativada;
    3. A opção "Mostrar o botão 'Esconder fitlros'" deve estar ativada;
    4. A opção "Mostrar o botão de 'Esconder fitlros' dentro da busca" deve estar ativada;
    5. A opção "Filtros como uma modal" deve estar desativada;
    6. A opção "Esconder cabeçalho da área de filtros" deve estar ativada;
    7. A opção "Esconder botão recolhível dos filtros" deve estar ativada;
    8. A opção "Exibir filtros horizontalmente" deve estar ativada;
    9. A opção "Não esconder filtros mesmo em dispositivos móveis" deve estar desativada;
    10. O tamanho horizontal dos filtros dee ser 250px;
    11. A borda dos filtros deve ter tamanho 0;
5. Em "Paginação", desative a opção "Mostrar o botão 'Ir para a página'";
6. Certifique-se de que a largura do contâiner está determinada como "Padrão".

#### 2.1.2 Configurações do template da Página do Item (página da atividade do evento)

No menu "Aparência" -> "Personalizar" -> scrolle até a seção "Item de _Nome da edição e do evento_".

Certifique-se de que:
1. Na área "Elementos do item do Tainacan, a terceira opção (Metadados, documento, anexos) esteja selecionada;
2. Em "Exibir rótulos de seção":
    1. A fonte das seções esteja "21px", peso 700;
    2. Os rótulos da seção "Documentos" e "Metadados" estejam todos em branco;
3. Em "Documentos e anexos", na aba "Geral":                                                            
![Configurações da área de documentos e anexos no menu personalizar](https://github.com/user-attachments/assets/acd06ac7-4a1a-416b-abf7-b08e66302a49)
    1. A segunda caixa de layout "Documentos e anexos em conjunto" esteja marcada;
    2. A opção "Esconder botão de baixar documento" esteja ativida;
    3. A opção "Desativar lightbox (modal de zoom) na visualização principal." esteja desativida; 
    4. A opção "Esconder o nome de arquivos no carrossel." esteja ativida; 
    5. A opção "Esconder a legenda dos arquivos." esteja ativida; 
    6. A opção "Esconder o nome dos arquivos." esteja ativida; 
    7. A opção "Esconder a descrição dos arquivos." esteja ativida;
    8. A opção "Esconder a legenda dos arquivos (lightbox)." esteja desativida;
    9. A opção "Esconder o nome dos arquivos (lightbox)." esteja ativida;
    10. A opção "Esconder a descrição dos arquivos (lightbox)." esteja ativida;  
3. Em "Documentos e anexos", na aba "Design", defina a "Altura máxima do slider principal" como "32vh";
4. Em "Metadados do item", na aba "Geral", certifique-se de que:
    1. A "Largura das colunas de metadados" esteja "200px";
    2. O "Título principal na lista de metadados" e a "Miniatura do item na lista de metadados" estejam ambos desativados;
5. Em "Metadados do item", na aba "Design", certifique-se de que:
    1. A fonte dos rótulos de metadado seja "16px", peso "600";
    2. A fonte dos valores dos metadados seja "16px", peso padrão;
6. Certifique-se que a opção "Exibir 'Itens relacionados a este' esteja desativada;
7. Em "Título de _Nome da edição e do evento_", na aba "Geral":
    1. O layout "Tipo 1" esteja selecionado;
    2. Os elementos "Caminho de navegação" e "Resumo" estejam desativados;
    3. Somente um metadado "Metadados do post" deve estar habilitado, acima do "Título";
    4. No elemento "Metadados do post, somente uma opção "Taxonomias" deve estar desabilitada. Os demais devem estar desativados. O estilo dos itens deve ser "Simples" e o divisor "Nenhum";
    5. Na opção "Taxonomias", deve estar selecionada a taxonomia "Tipo da atividade", com estilo "Padrão";
    6. O Espaçamento inferior do contêiner deve ser "40px";
8. Em "Título de _Nome da edição e do evento_", na aba "Design":
    1. Em "Fonte do título", certifique-se de que a fonte está com peso "500" e tamanhos: "24px" para desktop, "20px" para tablet, "16px" para mobile;
    2. A cor do título deve ser a cor 3 da paleta;
    3. Em "Fonte do meta", certifique-se de que a fonte está com peso "600", altura da linha 1.3 e tamanhos: "40px" para desktop, "30px" para tablet, "20px" para mobile; 
8. Com o tamanho das fontes customizados, retorne a aba "Geral" e desative o elemento "Título". Embora seu tamanho de fonte seja puxado destas configurações ele é carredado em outro local pelo tema;
9. Retornando à raiz das configurações da seção "Item de _Nome da edição e do evento_", certifique se na área de "Elementos":                                   
![Configurações a área de elementos da página do item no menu personalizar](https://github.com/user-attachments/assets/9696b3e8-c1be-4f29-93e1-7d32a976ec11)
    1. "Imagem destacada", "Caixa do autor" e "Posts relacionados" estejam desativados;
    2. "Caixa de compartilhamento", "Navegação de posts" e "Comentários" estejam ativados;
10. Em "Caixa de compartilhamento, na aba "Geral":
    1. Certifique-se de que a localização da caixa seja "Inferior";
    2. O título do módulo deve ser "Compartilhe com família e amigos";
    3. A tag do título do módulo deve ser H4;
    4. As redes ativadas devem ser "Facebook", "X", "Pinterest", "Linkedin", "Telegram", "WhatsApp" e "Email".
    5. O "Tamanho do ícone" deve ser "21px";
    6. O "Espaçamento inferior da caixa" deve ser "42px";
    7. A visibilidade deve estar ativa para todos os dispositivos;
10. Em "Caixa de compartilhamento, na aba "Design":
    1. A "Fonte do título do módulo" deve ter peso "700" e tamanho "21px";
    2. A "Cor da fonte do título do módulo" deve ser a cor 4 da paleta de cores;
    3. A borda deve ser "nenhum";

### 2.2. Definindo a coleção como a coleção de Eventos Atual

No menu "Aparência" -> "Personalizar" -> scrolle até a seção "Configurações do VisiteMuseus".

![Configurações extras no menu personalizar](https://github.com/user-attachments/assets/bde58da2-7152-4a6f-aa35-e9c811f7b49f)

A opção "Coleção de Evento Atual" deve ser ajustada para a coleção desejada. Mas lembre-se: **A partir do momento em que esta configuração for salva, esta será a coleção que aparecerá como evento na página administrativa da Instituição.** Você pode, é claro, voltar para esta configuração e definir a coleção anterior se desejar.

## 3. Configurações de Páginas WordPress

### 3.1. Criando a página da Edição do Evento

1. Acesse a lista de páginas do WordPress e clique em "Criar nova";
2. Defina como título da página, a edição antes do nome (por exemplo, 23ª Semana Nacional dos Museus);
3. Na barra lateral direita do Editor de Blocos há uma aba "Página", onde pode se definir:
    * O status da publicação, que em um primeiro momento pode ser Privado, ou mesmo agendado, mas que deverá ser Público no futuro;
    * O link, que idealmente deve incluir a edição (por exemplo `23-semana-nacional-dos-museus`);
    * A "ascendência", que define que esta página será uma página filha de "Eventos";
![Configurações da página da Edição](https://github.com/user-attachments/assets/8dc611dc-0ec3-4cc3-8778-1d7a8ec9685a)

4. Para inserir de forma rápida o *layout* esperado na página, vá para o botão no canto superior esquerdo de "+" e escolha, na lista de padrões o padrão "Conteúdo da página de edição de evento":

![image](https://github.com/user-attachments/assets/44155a13-1599-4839-a8cb-acf3e23bc0cb)

Com este padrão, os elementos que devem existir na página estarão prontos. Resta agora alterar o conteúdo. Nominalmente:

   * Trocar as cores desejadas;
   * Trocar os banners, tanto a versão desktop com mobile;
   * Trocar os link do botão "Saiba mais", que deve linkar para a página genérica do Evento (Primavera dos Museus ou Semana Nacional de Eventos);
   * Configurar o bloco de "Lista de Facetas do Tainacan" para carregar as facetas do metadado "Instituição" da coleção do evento atual;
   * Configurar o bloco de "Busca Facetada do Tainacan" para listar a coleção do evento atual;

5. Por fim, há alguns ajustes de opções do tema relacionada à página. No canto superior direito do editor, há um ícone "B" com configurações do tema. Clique nele e faça dois ajustes:

![Opções do tema no editor de páginas](https://github.com/user-attachments/assets/bea1dd0d-2c54-4448-bdf6-76c80058aff1)
   
   * Vá em "Título da página" e defina como "Desativado" (o título da página passará a ser criado não pelo template da página, mas pelos blocos em si;
   * Vá em "Espaçamento vertical da área do conteúdo" -> "Personalizado" -> "Apenas inferior";

### 3.2. Criando as páginas internas da Edição do Evento

As páginas internas da Edição do Evento são as três que serão linkadas na configuração da coleção. Para criar elas, pode ser seguido o mesmo fluxo descrito acima para a edição do evento, com as seguintes modificações:
* Ao invés de publicar as páginas, deixe-as privadas. O link estará disponível para os usuários que forem Gestor de Eventos;
* Ao definir a "ascendência" da página, ao invés de defini-las como filhas da página "Eventos", torne-as filhas diretas da página recém criada da Edição do Evento;
* Ao inserir os padrões de bloco, os nomes mudarão para a página respectiva ("conteúdo da página de kit digital do evento", "conteúdo da página de cronograma do evento", etc);

**Com todas as páginas criadas, lembre-se de atualizar as configurações do formulário de edição da coleção no Tainacan.**

### 3.3. Adicionando a página da edição de evento ao Menu Principal

* Acesse o Painel Administrativo do WordPress: "Menu lateral" -> "Aparência" -> "Menus" e confirme que está selecionado o Menu Principal para edição.
* No painel lateral em "Páginas" procure o checkbox da página de edição recém criada e selecione para adicionar;
* Reordene o item recém adicionado colocando-o abaixo da página do seu evento;

### 3.4. Adicionando a página da edição de evento à página Inicial

* Acesso Painel Administrativo do WordPress: "Menu lateral" -> "Páginas" e procure a página "Home". Clique em editar;
* Procure o bloco com a imagem do evento atual e troque tanto a imagem quanto seu link pela página do evento criada;