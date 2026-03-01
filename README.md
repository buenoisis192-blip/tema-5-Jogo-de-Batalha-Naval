# tema-5-Jogo-de-Batalha-Naval
def criar_tabuleiro():
    tabuleiro = []
    for i in range(5):
        linha = ["~"] * 5
        tabuleiro.append(linha)
    return tabuleiro
    def mostrar_tabuleiro(tabuleiro):
    for linha in tabuleiro:
        print(" ".join(linha))
        def posicionar_navio():
    linha = random.randint(0, 4)
    coluna = random.randint(0, 4)
    return linha, coluna
    def jogar():
    tabuleiro = criar_tabuleiro()
    navio_linha, navio_coluna = posicionar_navio()
    tentativas = 5

    print("=== BATALHA NAVAL ===")

    while tentativas > 0:
        mostrar_tabuleiro(tabuleiro)

        linha = int(input("Digite a linha (0-4): "))
        coluna = int(input("Digite a coluna (0-4): "))

        if linha == navio_linha and coluna == navio_coluna:
            print("💥 Você acertou o navio!")
            tabuleiro[linha][coluna] = "X"
            break
        else:
            print("🌊 Água!")
            tabuleiro[linha][coluna] = "O"
            tentativas -= 1
            print("Tentativas restantes:", tentativas)

    if tentativas == 0:
        print("Você perdeu! O navio estava em:", navio_linha, navio_coluna)
