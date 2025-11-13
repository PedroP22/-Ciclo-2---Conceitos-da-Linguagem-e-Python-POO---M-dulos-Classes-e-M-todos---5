def inverter_palavras(frase):
    palavras = frase.split()
    invertidas = [palavra[::-1] for palavra in palavras]
    return ' '.join(invertidas)

frase = input("Digite uma frase: ")
print(inverter_palavras(frase))
