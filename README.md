## Projeto 16 - Formulário de Contato Animado

### 🚀 Sobre o Projeto 

Este projeto consiste em uma landing page com um formulário de contato. Ele inclui campos para nome, e-mail e mensagem, além de uma imagem ilustrativa. A principal característica é a animação dos rótulos (label) dos campos, que flutuam para o topo quando o campo recebe o foco ou é preenchido.

### 🛠️ Tecnologias e Conceitos Abordados

#### HTML5

Neste projeto, utilizei a tag <form> para encapsular o formulário. O uso de input com o atributo required é uma boa prática de validação básica. A tag <label> foi crucial para a interação e animação no CSS, e a tag <textarea> foi utilizada para o campo de mensagem. A tag 'input type="submit' foi usada para o botão de envio.

#### CSS3

O uso de position: relative e position: absolute em conjunto foi fundamental para o posicionamento do label dentro dos campos. As pseudoclasses :focus e :valid foram usadas para acionar a mudança de estilo dos campos e labels quando o usuário interage. Para o campo de texto, usei a pseudoclasse :not(:placeholder-shown), que permite a animação do label mesmo quando o campo está preenchido, mas não está em foco. Por fim, a propriedade pointer-events: none foi essencial para permitir que o clique do mouse "passe" pelo label e atinja o campo de entrada, o que é fundamental para a funcionalidade da animação.

### 💻 Como Executar:

Instale o arquivo no seu computador, e abra no seu navegador de preferencia.
