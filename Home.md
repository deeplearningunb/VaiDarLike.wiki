# VaiDarLike

* Repositório dedicado a introduzir conhecimentos de _Deep Learning_  aplicados à Data Sets disponibilizados pela plataforma [Youtube](https://www.youtube.com)


![Logo](./images/video.png)

<p align="center">
    <sub>"Vai Dar Like?"</sub>
</p>


# Membros da Equipe
||Nome|GitHub|
|-|----|------|
|<img src="https://avatars0.githubusercontent.com/u/26889570?s=460&v=4">|Filipe Dias|[@filypsdias](https://github.com/filypsdias)|
|<img src="https://avatars2.githubusercontent.com/u/38890440?s=460&v=4">|Bruno Félix|[Bruno-Felix](https://github.com/Bruno-Felix)|
|<img src="https://avatars1.githubusercontent.com/u/31940073?s=460&v=4">|Lucas Dutra|[lucasdutraf](https://github.com/lucasdutraf)|
|<img src="https://avatars2.githubusercontent.com/u/37874689?s=460&v=4">|Guilherme Mendes|[@guilherme-mendes](https://github.com/guilherme-mendes)| 
|<img src="https://avatars2.githubusercontent.com/u/40740008?s=460&v=4">|Lucas Fellipe|[@lucasfcm9](https://github.com/lucasfcm9)|
|<img src="https://avatars2.githubusercontent.com/u/42192251?s=460&v=4">|Caio Fernandes|[@caiovfernandes](https://github.com/caiovfernandes)|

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