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

🐍 O QUE É PYTHON
 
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
