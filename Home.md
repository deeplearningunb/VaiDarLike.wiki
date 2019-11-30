# VaiDarLike

* Repositório dedicado a introduzir conhecimentos de _Deep Learning_  aplicados à *DataSets* disponibilizados pela plataforma [Youtube](https://www.youtube.com)


![Logo](./images/video.png)

<p align="center">
    <sub>"Vai Dar Like?"</sub>
</p>

# Mas o que é o *YouTube*?
<p align="justify"> &emsp;&emsp;<i>Youtube</i> é uma plataforma de compartilhamento de vídeos onde qualquer usuário pode assistir, compartilhar, dar <i>like</i>, comentar e dar upload dos seus próprios vídeos. Os serviços do <i>Youtube</i> podem ser acessados de qualquer plataforma que possua suporte para o <i>Youtube</i>.</p>
<p align="justify"> &emsp;&emsp;Criado desde 2005 por três ex-funcionários do <i>PayPal</i> - Chad Hurley, Steve Chen e Jawed Karim, a plataforma ajuda milhões de pessoas a se interagirem em volta de conteúdos que elas têm em comum.</p>
<p align="justify"> &emsp;&emsp;Os milhares de vídeos que são enviados para o <i>Youtube</i> diariamente possuem inúmeras maneiras de interação entre o produtor de conteúdo e o seu público, como <i>likes</i>, comentários e o compartilhamento de vídeo.</p>

# Gerando títulos por *LSTM*

A Modelagem de Linguagem é o principal problema para várias tarefas de processamento de linguagem natural, como fala para texto, sistema de conversação e resumo de texto. Um modelo de linguagem treinado aprende a probabilidade de ocorrência de uma palavra com base na sequência anterior de palavras usadas no texto. Os modelos de idiomas podem ser operados em nível de caractere, nível de sentença ou mesmo a nível de parágrafo. Neste projeto, utilizamos  um modelo de linguagem para gerar texto em linguagem natural implementando e treinando a **Rede Neural Recorrente *(RNN)*** de última geração. [(fonte)](https://medium.com/phrasee/neural-text-generation-generating-text-using-conditional-language-models-a37b69c7cd4b)

<br>

A modelagem de linguagem requer dados de entrada de sequência, pois, dada uma sequência (de palavras / tokens), o objetivo é prever a próxima palavra.

![LSTM](https://user-images.githubusercontent.com/42192251/69904838-97b72c00-138a-11ea-810d-bbaeec27951e.png)

<br>

Diferentemente das redes neurais feed-forward nas quais as saídas de ativação são propagadas apenas em uma direção, as saídas de ativação dos neurônios se propagam em ambas as direções (das entradas às saídas e das saídas às entradas) nas redes neurais recorrentes. Isso cria loops na arquitetura da rede neural, que atua como um 'estado de memória' dos neurônios. Esse estado permite que os neurônios se lembrem do que foi aprendido durante a execução.

O estado da memória nas **RNNs** oferece uma vantagem sobre as redes neurais tradicionais, mas um problema chamado _Vanishing Gradient_ está associado a elas. Nesse problema, ao aprender com um grande número de camadas, fica muito difícil para a rede aprender e ajustar os parâmetros das camadas anteriores. Para resolver esse problema, um novo tipo de **RNNs**, chamado Modelos LSTMs (Long Short Term Memory), foi desenvolvido.

Os LSTMs têm um estado adicional chamado 'estado da célula' através do qual a rede faz ajustes no fluxo de informações. A vantagem desse estado é que o modelo pode lembrar ou esquecer as inclinações mais seletivamente. 

### Adicionamos tres camadas no modelo:
#### Camada de entrada: 
Obtém a sequência de palavras como entrada Camada LSTM: Calcula a saída usando unidades LSTM. Adicionamos 100 unidades na camada, mas esse número pode ser ajustado posteriormente. 
#### Camada de droupout:
Uma camada de regularização que desliga aleatoriamente as ativações de alguns neurônios na camada LSTM. Ajuda na prevenção do excesso de encaixe. 
#### (Camada opcional) Camada de saída: 
Calcula a probabilidade da melhor palavra possível possível como saída Vamos executar este modelo para um total de 50 épocas, mas pode ser experimentado ainda mais.


### Como executar

Pré-requisitos: [Docker](https://docs.docker.com/).

* **Primeiro passo**: Inicie o container (Isso pode demorar um pouco). 
_Pode necessitar de permissões de administrador para executar este comando_.  


```bash
$ docker-compose up
```

ou  

```bash
$ sudo docker-compose up
```

* **Segundo passo**: Após inicialização do container, uma mensagem de log aparecerá.  

![Logs](./images/logExample.png)

* **Terceiro passo**: Copie a mensagem de log similar a destacada na imagem e cole-a em seu navegador de preferência. _Esse link em específico é necessário devido ao token que o jupyter notebook requere em sua inicialização_

* **Quarto passo**: Acesse o arquivo `.ipynb` no jupyter notebook dashboard.

* **Quinto passo**: Navegue até a opção _cell_ e escolha a opção _"Run All"_. 
**O computador pode demorar um pouco para executar todos os algoritmos**

Caso queira parar o container, apenas pressione Ctrl + C e espere.