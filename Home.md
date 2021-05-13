# Primeiro projeto de Linguagens de Programação.
Para EEL670 projetamos um site o qual funciona como repositório para provas, listas de exercícios livros das diversas matérias de engenharia. Esta plataforma permite os usuários fazerem cadastro, acessarem, descarregarem e comentarem em cada uma dos documentos.

# Ferramentas
A linguagem principal usada foi Python com ajuda da livraria Flask e os seguintes módulos:
- **Flask WTForms** para captar dados do usuário com facilidade.
- **Flask SQLAlchemy** para manejar as data-bases.
- **Flask Bcrypt** para fazer o hash das senhas.
- **Flask Login** para possibilitar a autenticação dos usuários.

# Estrutura do programa
Nosso aplicativo é modularizado de forma apropriada como pode ser visto aqui:

     run.py
     app/
       __init__.py
       routes.py
       forms/
         cadastro.py
         login.py
       models/
         discentes.py
         docentes.py
       templates/
         layout.html
         default.html
         home.html
         cadastro.html
         login.html
       static/
         main.css
Perceba que a ordem dos diretórios e documentos está conforme sua relevância e nao como é normalmente organizado no GitHub.
# Sobre a equipe
Somos alunos de Engenharia de Controle e Automação e dividimos as tarefas da seguinte forma:
- Caio Castro - [DRE] - [Tarefa]
- Diego Freitas - [120036577] - [Tarefa]
- Henrique Marques - 120034428 - [Tarefa]
- Igor [sobrenome] - [DRE] - [Tarefa]
