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

## **Android**

A App consiste em duas atividades básicas:

 * Login
 * MainActivity

O entry point é a página de Login, em que o utilizador deve escrever o seu nome e inserir o endereço IP do servidor localizado no Raspberry Pi. Quando o botão "Submit!" é carregado, a atividade Login guarda essa informação em variáveis globais que são acedidas por uma ViewModel para inicializar o nosso gRPC service. Em seguida, ele executa a MainActivity, que é onde todas as interações com o sistema ocorrem.

Este projeto foi baseado no exemplo gRPC-Kotlin disponível no site do gRPC. O ficheiro .proto que define o nosso serviço gRPC localiza-se na pasta \AndroidApp\protos e código principal na pasta \AndroidApp\android. As demais pastas são necessárias para o build do gRPC service.