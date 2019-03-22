# Ambiente Python para Data Science em sua máquina local!

Este tutorial tem o objetivo de guiá-lo passo-a-passo para instalar tudo que for necessário para rodar a maior parte dos projetos e estudos de ciência de dados.

Obviamente, é possível que você utilize alguma ferramenta online como o Google Colab, caso não queria instalar nada localmente na sua máquina. Neste caso, este tutorial não é para você.

Se estiver vendo este documento fora do [nosso grupo de Slack J!Quant Academy](https://bit.ly/Jqaslack), junte-se a nós!

## 1 - Instalar o Anaconda
- Vá até o [site do Anaconda](https://www.anaconda.com/distribution/)
- Clique no seu sistema operacional: Windows, macOS ou Linux.
- Faça o download: Python 3.7 version, 64bit (botão verde escrito Download, da esquerda) (614MB)
  - Durante a instalação, MARCAR a opção: "Add Anaconda to my PATH environment variable"

## 2 - Criar ambiente dentro do conda

- Uma vez que o anaconda esteja instalado, abra o seu "Command Prompt" ou "Terminal" se você estiver em ambiente macOS/linux
- digite: **python** e pressione enter
  - você deverá ler algo como: Python 3.7 |Anaconda custom (64-bit) ....
  - isso significa que deu tudo certo na instalação.
  - digite **quit()** e pressione enter para sair do ambiente python e voltar ao prompt/terminal.

O próximo passo, criar um ambiente, não é obrigatório, mas é altamente recomendável para que você tenha organização entre seus projetos e também para evitar conflitos de versões entre packages. Caso não queira fazer este passo, continue na seção 3.

- digite: **conda create -n NOME_DO_AMBIENTE python=3.6**, no lugar de *NOME_DO_AMBIENTE* use um nome bem criativo, esse será o nome do ambiente que vamos trabalhar!
- uma série de packages serão instalados, digite **y** para aceitar.
Você agora acabou de criar um novo ambiente *python* dentro da sua máquina.

Isso significa que você pode entrar dentro deste ambiente, e instalar as bibliotecas necessárias para um determinado projeto. Estas bibliotecas ficarão disponíveis apenas quando você executar um *script* ou um jupyter notebook utilizando este ambiente.

**Esta é uma maneira de deixar projetos separados, com suas respectivas dependências de bibliotecas, organizados e sem o risco de que um projeto atrapalhe o outro.**

## 3 - Acessar e configurar ambiente
Agora que o ambiente foi criado, basta acessá-lo.

- Para usuários Windows, digite: **activate NOME_DO_AMBIENTE**
- Para usuários linux/macOS, digite: **source activate NOME_DO_AMBIENTE**

Dentro do prompt, o nome do ambiente irá aparecer entre parênteses antes da linha de comando. Isso indica que você está dentro dele.

Digite agora cada um dos comandos abaixo (dando enter ao final :slightly_smiling_face: )

```
conda install numpy matplotlib pandas scikit-learn scipy seaborn statsmodels
pip install xgboost
pip install lightgbm
```

vai rodar em cpu
```
pip install tensorflow 
```

vai rodar na sua gpu. Se não tem certeza, rode o comando de cima apenas
```
pip install tensorflow-gpu 
```
Continue com os comandos abaixo também.
```
pip install tensorflow-probability
conda install pytorch torchvision cudatoolkit=10.0 -c pytorch #habilitado para gpu - opcional também no primeiro momento
conda install ipython
conda install jupyter
conda install -c conda-forge jupyter_contrib_nbextensions
```
Para instalar o pystan e o fb prophet, siga estas instruções (fonte - github issues do pystan):

```
conda install libpython
conda install -c msys2 m2w64-toolchain=5.3.0
pip install pystan
pip install fbprophet
```

## 4 - Acessar o Jupyter Notebook
Agora é a hora de inicializar o Jupyter Notebook - que é uma interface de progamação amigável para quem está aprendendo e testando, e que possui a facilidade de rodar dentro do seu Google Chrome (ou outro browser que você utilize)

Para iniciar, digite:
```
jupyter notebook
```

![Jupyter](https://github.com/jquant/JQAcademy/tree/pilot/Images/Jupyter.PNG | width=48)

Uma tela do seu navegador deve se abrir com um explorador de arquivos. É recomendado criar uma pasta para seus projetos para manter seus códigos organizados, neste caso você pode tanto navegar:
- pelo explorador de arquivos aberto em seu *browser* e criar a pasta no local desejado,
- pelo prompt de comando usando o comando **cd** seguido do caminho para o local desejado ou com o **ls** para o MAC, e então abrir o Jupyter nesse local digitando **jupyter notebook**.

Agora, você pode criar um novo "notebook", selecionando *New* e a opção *Python 3*.

Neste momento podemos dizer que o seu ambiente básico está configurado corretamente, e você está pronto para começar!

Até o próximo tutorial!]

-Dionísio
:sunglasses: