# Sal-rio_reajustado
Solução para o desafio de Linguagem de Programação IV.
def calcular_reajuste_salarial():
    """
    Recebe o salário de um colaborador, aplica o reajuste conforme o critério
    e calcula o aumento real descontado a inflação.
    """
    INFLACAO = 0.038  # Inflação do período: 3,8%

    # 1. Entrada do salário
    while True:
        try:
            salario_antes = float(input("Digite o salário atual do colaborador (R$): ").replace(',', '.'))
            if salario_antes <= 0:
                print("O salário deve ser um valor positivo.")
            else:
                break
        except ValueError:
            print("Entrada inválida. Por favor, digite um número.")

    # 2. Determinação do percentual de aumento
    if salario_antes <= 280.00:
        percentual_aumento = 0.20  # 20%
    elif salario_antes <= 700.00:
        percentual_aumento = 0.15  # 15%
    elif salario_antes <= 1500.00:
        percentual_aumento = 0.10  # 10%
    else:  # Salários acima de R$ 1500,00
        percentual_aumento = 0.05  # 5%

    # 3. Cálculo dos valores
    valor_aumento = salario_antes * percentual_aumento
    salario_novo = salario_antes + valor_aumento

    # 4. Cálculo do aumento real
    # O aumento nominal é o aumento percentual aplicado.
    # A fórmula para o aumento real aproximado é: (Aumento Nominal - Inflação) / (1 + Inflação)
    # Mas, para simplificar e seguir o contexto do exercício, vamos usar a diferença no valor total.
    
    # Salário corrigido pela inflação (se não houvesse aumento)
    salario_corrigido_inflacao = salario_antes * (1 + INFLACAO)
    
    # Aumento real (valor nominal do novo salário - valor corrigido pela inflação)
    # É o quanto o novo salário está "acima" do que seria apenas a reposição da inflação.
    valor_aumento_real = salario_novo - salario_corrigido_inflacao

    # 5. Apresentação dos resultados na tela
    print("\n" + "="*40)
    print("         ✨ DETALHES DO REAJUSTE ✨")
    print("="*40)
    
    print(f"1. Salário antes do reajuste: R$ {salario_antes:,.2f}".replace(",", "X").replace(".", ",").replace("X", "."))
    
    # Converte o percentual para formatação de exibição (ex: 0.20 -> 20.00%)
    percentual_exibicao = percentual_aumento * 100
    print(f"2. Percentual de aumento aplicado: {percentual_exibicao:.2f}%")
    
    print(f"3. Valor do aumento: R$ {valor_aumento:,.2f}".replace(",", "X").replace(".", ",").replace("X", "."))
    print(f"4. Novo salário, após o aumento: R$ {salario_novo:,.2f}".replace(",", "X").replace(".", ",").replace("X", "."))
    print("-" * 40)
    
    # Exibe o valor do aumento real
    print(f"Inflação do período: {INFLACAO * 100:.2f}%")
    # Para o ponto 5, o aumento real é o valor que o salário efetivamente ganhou acima da inflação.
    print(f"5. Valor do aumento real (descontada a inflação): R$ {valor_aumento_real:,.2f}".replace(",", "X").replace(".", ",").replace("X", "."))
    print("=" * 40)

# Execução do programa
if __name__ == "__main__":
    calcular_reajuste_salarial()


