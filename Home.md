Welcome to the automatic-lights wiki!

Este projeto consiste em 3 partes principais: 
 * Raspberry Pi;
 * Arduino;
 * Android.

A comunicação entre o Arduino e o Raspberry Pi é feita através de USB serial, enquanto a comunicação entre o Android e o Raspberry Pi é feita por Wi-Fi através de gRPC.

## **Arduino**

O Arduino tem como inputs: 2 detetores de infravermelhos (analógico) e 1 sensor de luminosidade (analógico); e tem como output uma lâmpada (digital).

Para detetar a entrada de saída de pessoas na sala dois pares de detetor/emissor de infravermelho são colocados um a seguir ao outro. Quando se deteta alguém a passar no 2º par (a leitura vinda do detetor fica a baixo de um certo threshold) a seguir à deteção no 1º par, sabemos que uma pessoa está a entrar. Se a ordem de deteção for a contrária sabemos que uma pessoa está a sair. Se existir uma deteção num dos pares que não seja seguida, num período de 4s, por uma deteção no outro par, é considerado que não houve ninguém a sair ou entrar. 

Para monitorizar a luminosidade da sala utiliza-se o sensor de luz, sendo que se a leitura deste passar abaixo de um certo threshold, existe demasiada luminosidade dentro da sala, e vice-versa. Devido a questões experimentais existe um debounce que tem de ser realizado da leitura vinda do sensor. Isto é, o Arduino só reconhece uma variação de um estado para o outro se o sensor permanecer num determinado estado por 0,5s.

O Arduino envia por comunicação série ao Raspberry Pi 4 comandos: "Entered" quando alguém entra na sala, "Left" quando alguém sai da sala, "1" quando o sensor passa de demasiada luz para pouca luz e "0" quando o sensor passa de pouca luz para demasiada luz.

O Arduino recebe ainda do Rasperry Pi uma ordem para ligar ("1") ou desligar a luz ("0").



## **Raspberry Pi**

O Raspberry Pi é o centro de comando do projeto, sendo o responsável por emitir e receber sinais tanto do Arduino como da aplicação Android. 

A partir da informação vinda do Arduino o Raspberry toma uma decisão sobre como deve estar o estado da lâmpada e, conformemente, envia um comando ao Arduino para ligar ou desligar a luz (ou nenhum comando se o estado for para manter). 
  
A comunicação entre o Android e o Raspberry é feita através de gRPC, com o Raspberry como _server_ e o Android como _client_. A partir deste protocolo são implementadas duas funções: _TurnOnOff_ e _status_. A função _TurnOnOff_ é implementada quando um dos utilizadores Android pede para apagar ou ligar a luz. A partir deste pedido e da informação sobre o estado do sistema, o Raspberry toma uma decisão sobre se cumpre ou não o desejo do utilizador, enviando de volta ao Android o estado da lâmpada e se o pedido foi sucedido ou não. Já a função _status_ é executada de 2 em 2 segundos, onde o Android pede ao Raspberry toda a informação relevante sobre o estado do sistema (estado da lâmpada, luminosidade e os participantes ligados nesse momento à app Android) e envia por sua vez ao Raspberry o nome do utilizador que efectua o pedido. A partir da informação enviada durante a execução da função _status_ (o nome e o endereço IP do utilizador), o Raspberry vai compilar uma lista de participantes ligados à app Android. Sempre que um novo utilizador se ligar à app (ou seja, executar uma função status) o Raspberry imprime uma mensagem de boas-vindas a esse utilizador no ecrã. Por outro lado, sempre que um utilizador deixar de estar ligado à app por mais do que determinado período de tempo (10 s) o Raspberry retira-o da lista de participantes.


## **Android**

A App consiste em duas atividades básicas:

 * Login
 * MainActivity

O entry point é a página de Login, em que o utilizador deve escrever o seu nome e inserir o endereço IP do servidor localizado no Raspberry Pi. Quando o botão "Submit!" é carregado, a atividade Login guarda essa informação em variáveis globais que são acedidas por uma ViewModel para inicializar o nosso gRPC service. Em seguida, ele executa a MainActivity, que é onde todas as interações com o sistema ocorrem.

Este projeto foi baseado no exemplo gRPC-Kotlin disponível no site do gRPC. O ficheiro .proto que define o nosso serviço gRPC localiza-se na pasta \AndroidApp\protos e código principal na pasta \AndroidApp\android. As demais pastas são necessárias para o build do gRPC service.