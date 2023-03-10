TG2 - Modelagem de negócio e prototipação

Modelo de Domínio:


1. Realize a modelagem de domínio para o projeto;
![image](https://user-images.githubusercontent.com/83477861/224351548-933e1554-1a24-469c-98dc-d7fc404105a1.png)



2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;


3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;

Pagamento:

Contexto: Clientes precisam realizar o pagamento dos itens escolhidos no carrinho.
Problema: Os clientes após selecionarem os produtos que desejam comprar na lanchonete escolhida devem realizar o pagamento utilizando o método de melhor opção para o usuário, o pagamento requer um conjunto de passos que sejam de fácil visualização e entendimento.
Fatores:
O cliente deve visualizar os produtos escolhidos;
O pedido é criado e o cliente visualiza o subtotal a ser pago;
As opções de pagamento devem aparecer na tela para a escolha do cliente;
Após a confirmação do pagamento escolhido o cliente escolhe o horário adequado para retirada e recebe o produto no horário indicado.
Solução: O processo de comprar pode ser organizado como um carrinho de compras, contendo todas as informações que o cliente deve saber e o carrinho pode ser editado, quando finalizado é gerada uma fatura com diferentes métodos de pagamento e meios de retirada.




Escolha do produto:
Contexto: Cliente precisa escolher produto que deseja comprar;
Problema: O cliente deve logar ou fazer seu cadastro para poder acessar as lanchonetes disponíveis e escolher de acordo com o catálogo os produtos que deseja consumir.
Fatores:
* O cliente deve visualizar as opções de lanchonete ou restaurantes disponíveis;
* Após a escolha da lanchonete será exibido o catálogo para a escolha do produto;
* Após o acesso do catálogo o usuário indica quais produtos deseja consumir e quantidades específicas;
* Ao prosseguir o cliente pode finalizar a compra e visualizar o carrinho.
Solução: A classe CatalogoProdutos e Lanchonete indicam as possibilidades de escolha que o cliente pode ter, além dos preços, quantidades e descrições de cada produto indicado, junto a classe Estoque, o cliente confere se o produto de escolha está ainda disponível e após finalizar a escolha dos itens o cliente ainda pode editar o carrinho, excluir o pedido ou prosseguir para pagamento.

As modificações feitas envolvem a criação da classe Estoque e descrição de algumas classes, além da classe interface da validação do pagamento. As Partes descritas com base nos casos de uso são a classe Pagamento, Venda, Usuário e todas as classes herdadas por elas no diagrama.


Prototipação:


1. Tendo em vista as interações que os usuários terão com o sistema proposto, elabore a prototipação das telas e navegabilidade. Façam essa atividade utilizando a ferramenta Figma.
Frame 1: 
Frame destinado a criação do cadastro do usuário. O usuário deverá preencher com dados pessoais como nome, TIA, e-mail e senha.
![image](https://user-images.githubusercontent.com/83477861/224351844-6e8c7d3a-59ee-4f35-8f20-a673cb922efc.png)

Frame 2:
Frame destinado a adicionar o método de pagamento e deixar o método de pagamento salvo no aplicativo. Nas opções abaixo, há a escolha de deixar salvo seu cartão de débito ou crédito e outros (como por ex vales- refeições).  
![image](https://user-images.githubusercontent.com/83477861/224351972-3ad4d96d-60ac-40c6-86db-beb8acfb3b8e.png)

Frame 3:
Frame destinado a escolha de pagamento. Com as informações do cartão salvas no aplicativo, o usuário tem as opções de pagamento facilitadas na hora da compra. 
![image](https://user-images.githubusercontent.com/83477861/224352152-e36ffd6f-c59b-462b-9851-e35a37b8ce5d.png)

Frame 4:
Frame destinado a área de login do usuário. Para ter acesso, é necessário preencher os campos com o TIA  e a senha criada. 
![image](https://user-images.githubusercontent.com/83477861/224352222-e3d573bf-8f2e-4bba-8e62-db5ba603d685.png)

Frame 5:
Este frame é destinado na escolha da lanchonete/restaurante do usuário, onde possui o registro de todas as lanchonetes cadastradas no aplicativo.
![image](https://user-images.githubusercontent.com/83477861/224352346-61710db8-909f-4fc3-a763-59eea2771894.png)

Frame 5:
Este frame é destinado na escolha da lanchonete/restaurante do usuário, onde possui o registro de todas as lanchonetes cadastradas no aplicativo.
![image](https://user-images.githubusercontent.com/83477861/224352449-aa057eec-2c10-48a0-b9e4-c5f2754d27f0.png)

Frame 6:
Este frame é destinado na confirmação do pedido feito pelo usuário, tendo a possibilidade de visualização dos produtos escolhidos, acrescentar e/ou retirar o produto. Com isso, quando o pedido estiver confirmado é só selecionar ir para pagamento.
![image](https://user-images.githubusercontent.com/83477861/224352609-68c77a6c-bb9b-4de6-b6ec-dc443b261015.png)

Frame 7:
Este frame é destinado na escolha do cardápio da lanchonete/restaurante feita pelo usuário, ou seja, após o usuário selecionar o restaurante desejado, ele será encaminhado para a página de cardápios possuídos por essa lanchonete, podendo escolher qualquer um deles.
![image](https://user-images.githubusercontent.com/83477861/224352787-da98b796-83c2-4493-a9da-82a0e6cb6acd.png)

Frame 8:
Este frame é destinado na escolha dos produtos, feita pelo usuário, ou seja, após o usuário selecionar o cardápio escolhido, será encaminhado para os produtos do cardápio, onde selecionará os produtos desejados. Por fim, com todos os produtos selecionados à sua escolha, o usuário seleciona Confirmar Escolhas.
![image](https://user-images.githubusercontent.com/83477861/224352952-cf4b85b4-8b77-4b44-be58-e946fee19d14.png)

Frame 9:
Este frame é destinado nos histórico de pedidos, na visualização do usuário, tendo acesso a data e seu número de Token.
![image](https://user-images.githubusercontent.com/83477861/224353144-4d0f2c84-d857-40e1-9151-7031a4b6da90.png)

Visão do funcionário


Frame 10: O funcionário/ gerente deverá cadastrar a lanchonete no aplicativo através dessa aba. As informações obrigatórias serão: nome da lanchonete, CNPJ da empresa e senha. 
![image](https://user-images.githubusercontent.com/83477861/224353305-9d48a589-1c39-47e7-a797-aef53dd00518.png)

Frame 11:
Frame destinado a visualização do pedido pelo funcionário. O funcionário abrirá o pedido do cliente pelo token gerado e terá acesso à visualização. Após a conclusão do pedido, o funcionário confirma a entrega do pedido. 
![image](https://user-images.githubusercontent.com/83477861/224353459-e1f13a43-322f-4f54-a215-30f94eb451bb.png)

Frame 12:
Este frame é destinado nos histórico de pedidos, na visualização do funcionário, tendo acesso a data e seu número de Token.
![image](https://user-images.githubusercontent.com/83477861/224353651-dd327b1e-9f9c-4e25-9f6d-98b36653cba0.png)


2.  Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.
Prototipação
[figma](https://www.figma.com/file/eb6cZfxFFdlYPE01DE6dnD/Untitled?node-id=6%3A161&t=IkBy44YjjyILrBsi-0)
