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