🖐️ SinalizeAI - Tradutor de Libras em Tempo Real

O SinalizeAI é um projeto de Visão Computacional focado em acessibilidade. O objetivo é capturar movimentos das mãos via webcam e traduzi-los instantaneamente para texto, facilitando a comunicação entre usuários de Libras e pessoas que não conhecem a língua.
🚀 Tecnologias Utilizadas

    Linguagem: Python 3.10+

    Visão Computacional: OpenCV & MediaPipe (Hand Tracking)

    Inteligência Artificial: Scikit-Learn (Random Forest/SVM)

    Manipulação de Dados: Pandas & NumPy

📂 Estrutura do Projeto
Plaintext

├── data/               # Datasets de pontos (CSV)
├── models/             # Modelos de IA treinados (.p ou .h5)
├── scripts/
│   ├── coletar_dados.py # Script para capturar landmarks da webcam
│   ├── treinar_ia.py    # Pipeline de treinamento do modelo
│   └── interface.py    # Execução em tempo real com tradução
├── requirements.txt    # Dependências do projeto
└── README.md           # Documentação

🛠️ Como Funciona (Pipeline)

    Extração de Features: Utilizamos o MediaPipe para extrair as coordenadas (x,y,z) de 21 pontos-chave da mão (landmarks).

    Processamento: Normalizamos as coordenadas em relação ao ponto do pulso para garantir que a tradução funcione independente da distância da câmera.

    Classificação: Um modelo de Machine Learning analisa a posição relativa dos dedos e classifica como uma letra ou sinal específico.

    Feedback: O texto traduzido é renderizado diretamente no feed da webcam em tempo real.

🏗️ Como Executar
1. Clonar o repositório
Bash

git clone https://github.com/seu-usuario/sinalize-ai.git
cd sinalize-ai

2. Configurar ambiente
Bash

python -m venv venv
source venv/bin/activate  # No Windows: .\venv\Scripts\activate
pip install -r requirements.txt

3. Treinar e Rodar

(Em desenvolvimento)

    Execute python scripts/coletar_dados.py para criar seu dataset.

    Execute python scripts/treinar_ia.py para gerar o modelo.

    Execute python scripts/interface.py para ver a mágica acontecer.

📝 Autor

Matheus Mendonça Porto Mathias

    Estudante de Ciência da Computação - UFES

    Pesquisador de IA
