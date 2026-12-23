# aprendendo programação BD
meus estudos sobre linguagens de programação e atualização de codigos
GIT, GITHUB e COMO SUBIR SEU PYTHON LÁ!
 
O QUE É O GIT?
 
 Ele guarda todo o histórico das alterações dos seus arquivos.
 
- Se você estragar o código, consegue voltar pra uma versão antiga!
- Dá pra criar ramificações (branch) pra testar coisas sem estragar o projeto principal!
- Funciona mesmo sem internet! 
 
 O QUE É O GITHUB?
 
O GitHub é o site online como um armazenamento e rede social
 
- Ele hospeda os projetos feitos com Git
- Você pode compartilhar seus códigos com outras pessoas
- Pode trabalhar em equipe no mesmo projeto
- Serve como um backup seguro dos seus programas

 O QUE É PYTHON
 
Python é uma linguagem de programação de alto nível, criada para ser simples, legível e versátil. Ela se aproxima muito da linguagem humana, o que facilita bastante o aprendizado, e pode ser usada para desenvolver programas, automações, sites, inteligência artificial, análise de dados, jogos e muito mais!
 
python
EXEMPLO COMPLEXO DE UM CODIGO PYTHON 
  
estoque = []

def cadastrar_produto():
    produto = {}
    produto['nome'] = input('Nome do produto: ')
    produto['preco'] = float(input('Preço: R$'))
    produto['quantidade'] = int(input('Quantidade: '))
    estoque.append(produto.copy())

def mostrar_estoque():
    print('\n===== ESTOQUE =====')
    for indice, item in enumerate(estoque):
        print(f'{indice+1} — {item["nome"]} | R${item["preco"]:.2f} | {item["quantidade"]} unidades')

while True:
    print('\n1 — Cadastrar produto')
    print('2 — Ver estoque')
    print('3 — Sair')
    opcao = int(input('Escolha: '))
    
    if opcao == 1:
        cadastrar_produto()
    elif opcao == 2:
        mostrar_estoque()
    elif opcao == 3:
        print('Saindo...')
        break
    else:
        print('Opção inválida!')

 GUIA COMPLETO DE MYSQL PARA INICIANTES
 O QUE É O MYSQL?
MySQL é um Sistema de Gerenciamento de Banco de Dados Relacional (SGBDR).
 
-  Banco de dados: É onde guardamos informações — como uma pasta cheia de cadernos
-  Relacional: Os dados podem se conectar entre si (ex: um cliente tem vários pedidos)
-  É gratuito, muito usado no mundo inteiro e funciona com quase todas as linguagens
 
 CONCEITOS BÁSICOS — ENTENDA A HIERARQUIA
plaintext
SERVIDOR
└── BANCO DE DADOS (banco_de_loja)
    └── TABELA (clientes)
        ├── COLUNAS (id, nome, email, idade)
        └── LINHAS/DADOS (1, "Maria", "maria@email.com", 28)
 
- Servidor: O programa que roda o MySQL (pode estar no seu PC ou na nuvem)
- Banco de Dados: Um "arquivo" que guarda tudo sobre um assunto específico
- Tabela: Uma "planilha" dentro do banco — cada tabela guarda um tipo de coisa
- Coluna: Cada tipo de informação (nome, idade, CPF...)
- Linha: Cada registro, cada entrada de dados
 
 
 OS 4 COMANDOS PRINCIPAIS — "CRUD"
 
Esses 4 comandos fazem TUDO o que precisamos com dados:
 
 C — CREATE (Criar/Inserir dados)
 
sql
  
INSERT INTO clientes (nome, idade) VALUES ('Carlos', 25);
 
 
Coloca uma informação nova na tabela
 
 R — READ (Ler/Consultar dados)
 
sql
  
SELECT * FROM clientes;
SELECT nome, idade FROM clientes WHERE idade > 18;
 
Busca e mostra as informações que você quer
 
 U — UPDATE (Editar/Atualizar dados)
 
sql
  
UPDATE clientes SET idade = 26 WHERE id = 1;
 
 
Altera uma informação que já existe
 SEMPRE use  WHERE ! Sem ele, você altera TODOS os registros!
 
 D — DELETE (Apagar dados)
 
sql
  
DELETE FROM clientes WHERE id = 1;
 
Remove uma informação
 CUIDADO! Apagou, sumiu! Sempre use  WHERE !
 
 
 
 COMANDOS AUXILIARES IMPORTANTES
Criar um banco novo
sql
CREATE DATABASE bancoteste;
Escolher qual banco usar
sql
USE bancoteste;
 
Criar uma tabela
sql
CREATE TABLE pessoas (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50),
    idade INT
); 
Ver todas as tabelas 
sql  
SHOW TABLES; 
Apagar um banco ou tabela
sql  
DROP DATABASE bancoteste;
DROP TABLE pessoas;

FIM
 
 Programação — Resumo Geral
 
 O que é programação?
 
Programação é o processo de criar conjuntos de instruções (código) para que um computador, celular ou máquina consiga executar tarefas. O programador transforma um problema real em um algoritmo, que é uma sequência lógica de passos para chegar a uma solução.
 
 Linguagens de programação
 
São as "línguas" que usamos para conversar com o computador. Cada uma tem um propósito:
 
- Python: automação, dados, IA, scripts
- JavaScript: sites, interfaces, aplicações web
- Java: aplicativos, sistemas empresariais
- C / C++: jogos, sistemas operacionais, programas de alto desempenho
- PHP: desenvolvimento web back-end
 
 Conceitos básicos comuns a TODAS as linguagens:
 
1. Variáveis: espaços para guardar informações (números, textos, valores verdadeiro/falso)
2. Estruturas condicionais:  if  /  else  — o programa toma decisões dependendo da situação
3. Laços de repetição:  for  /  while  — repetem um bloco de código quantas vezes forem necessárias
4. Funções: blocos de código criados para serem reutilizados em várias partes do programa
5. Vetores/Listas: servem para guardar vários valores de uma vez
 
 Banco de Dados
 
É onde guardamos as informações de forma permanente. Os SGBDs (Sistemas de Gerenciamento de Banco de Dados) podem ser relacionais (MySQL, PostgreSQL) ou não relacionais (MongoDB).

  Front-end e Back-end
 
- Front-end: é a parte que o usuário vê e interage (cores, botões, telas)
- Back-end: é a "parte es

MYSQL codes

🐬 3 Códigos MySQL
 
1️⃣ Criar um banco de dados
 
sql
  
CREATE DATABASE cadastro;
 
 
2️⃣ Criar uma tabela
 
sql
  
CREATE TABLE pessoas (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50),
    idade INT
);
 
 
3️⃣ Inserir um dado
 
sql
  
INSERT INTO pessoas (nome, idade) VALUES ('Carlos', 22);
