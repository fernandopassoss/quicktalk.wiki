
## **CDU01 - FAZER CADASTRO**

**Ator:** Usuário

**Garantia de sucesso:** Garante que um novo usuário crie uma conta.

**Fluxo Principal** 
* Novo usuário abre o programa
* Sistema exibe opção para criar conta
* Usuário digita suas informações nos campos solicitados, incluindo nome, e-mail, avatar e descrição
* Sistema cria a conta com as informações inseridas
 
**Fluxo Alternativo**
* Se as informações inseridas não forem válidas, o sistema exibe mensagens de erro


## **CDU02 - FAZER LOGIN**

**Ator:** Usuário Cadastrado
**Garantia de sucesso:** Garante que usuários cadastrados efetuam login.

**Fluxo Principal** 
* O sistema solicita ao usuário suas informações
* Usuário digita seu e-mail e confirma sua entrada
* O sistema verifica os dados inseridos
* Se dados inseridos válidos, sistema reconhece usuário, permitindo acesso
sistema exibe interface principal
 
**Fluxo Alternativo**
* Se as credenciais forem inválidas, o sistema exibe mensagens de erro



## **CDU03 - ENVIAR MENSAGENS**

**Ator:** Usuário Logado
**Garantia de sucesso:** O sistema garante que usuário possa enviar mensagens instantâneas com diferentes tipos de conteúdo, para outros usuários ou grupos.

**Fluxo Principal** 
* Usuário seleciona um contato ou grupo
* Usuário digita mensagem na caixa de texto 
* Usuário tem a opção de anexar uma mídia (texto, imagem, áudio, vídeo e animação)
* Usuário confirma mensagem em “enviar”
* O sistema registra a data e hora do envio
* A mensagem é entregue ao destinatário e exibida no chat                    
                                                 


## **CDU04 - CRIAR GRUPO**

**Ator:** Usuário Logado
**Garantia de sucesso:** Garante que os usuários possam criar grupos para a comunicação com diversos contatos.

**Fluxo Principal** 
* Usuário acessa seus contatos
* Usuário seleciona contatos
* Clica em “Criar grupo”
* Usuário digita um nome e confirma
* O sistema cria o grupo com os contatos selecionados
* O grupo aparece na lista de conversas



## **CDU05 - SELECIONAR ADMINISTRADOR**

**Ator:** Criador do Grupo
**Garantia de sucesso:** Garante que usuário criador do grupo ou administrador possa selecionar um ou mais novos administradores

**Fluxo Principal** 
* Usuário entra no grupo
* Usuário acessa as configurações de grupo
* Usuário clica em um membro do grupo e seleciona para torná-lo administrador
* O sistema atualiza as novas informações
 
**Fluxo Alternativo**
* Caso o membro selecionado já esteja como administrador, o sistema exibirá mensagens de erro



## **CDU06 - EDITAR CONTA**

**Ator:** Usuário Logado
**Garantia de sucesso:** O sistema garante que usuários possam editar as informações da sua conta.

**Fluxo Principal** 
* Usuário clica em seu perfil
* Usuário clica em “editar perfil”
* O sistema exibe todos os dados com a opção de editar
* Usuário edita as informações como nome, e-mail, avatar e descrição
* Usuário confirma edição
* Sistema atualiza as informações com os novos dados
 
**Fluxo Alternativo**
* Se as informações inseridas forem inválidas, o sistema exibe mensagens de erro



## **CDU07 - BUSCAR MENSAGENS**

**Ator:** Usuário Logado
**Garantia de sucesso:** Garante que os usuários possam fazer busca de mensagens em uma conversa

**Fluxo Principal** 
* Usuário entra na mensagem
* Clica no botão de busca na interface dentro da conversa
* Usuário digita a palavra-chave dentro do caixa de entrada
* Sistema realiza a busca
* Sistema atualiza e exibe resultados
 
**Fluxo Alternativo**
* Usuário digita palavra que não está dentro da conversa, sistema exibirá mensagem de erro

## CDU08 - ADICIONAR USUÁRIO AO GRUPO
**Ator:** Usuário administrador do grupo
**Garantia de sucesso:** Garante que o usuário administrador de um grupo consiga adicionar outros usuários neste grupo.

**Fluxo Principal**
* Usuário clica no nome do grupo para acessar as informações sobre ele.

* Clica no botão “Adicionar participantes”.
* Pesquisa e seleciona os usuários que serão adicionados no grupo.
* Sistema atualiza e o novo usuário é incluído no grupo.
Fluxo Alternativo
* O usuário pesquisado não existe, o sistema exibirá uma mensagem de erro.


## CDU09 - REMOVER USUÁRIO DO GRUPO
**Ator:** Usuário administrador do grupo
**Garantia de sucesso:** Garante que o usuário administrador do grupo consiga remover outros usuários do grupo.

**Fluxo Principal:**

* Usuário clica no nome do grupo para acessar as informações sobre ele.
* Clica no nome do usuário que deseja remover do grupo.
* Clica na opção “remover usuário do grupo”.
* Sistema atualiza e o usuário é removido do grupo.


## CDU10 - REMOVER CONTA 

**Ator:** Usuário Cadastrado
**Garantia de sucesso:** Garante que a conta do usuário será deletada.

**Fluxo Principal:**
* Usuário clica na sessão “Meu Perfil”.
* O usuário clica no botão de opção “Editar conta”.
* O usuário clica no botão “Deletar conta”.
* Para deletar a conta, o usuário deve confirmar que é realmente o dono da
conta digitando e-mail.
* O sistema apresenta uma mensagem de confirmação, para confirmar que o
usuário realmente quer deletar a conta.
* Quando o usuário confirma, o sistema atualiza e volta para a tela principal do
sistema, com as opções de criar conta ou fazer login.

## CDU11 - VISUALIZAR MENSAGEM

**Autor:** Usuário
**Garantia de sucesso:** Garante que o usuário visualize uma mensagem que foi recebida por ele.

**Fluxo Principal:**

* O usuário recebe uma notificação com a mensagem e o nome do usuário que enviou a mensagem para ele.
* Ao clicar na notificação, o usuário é direcionado para a página de conversa com o usuário que enviou a mensagem.
* A mensagem fica marcada como visualizada, o emissor consegue saber se o receptor visualizou ou não a mensagem.
