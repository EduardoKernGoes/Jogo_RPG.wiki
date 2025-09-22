... é um rpg de turno onde cada pessoa deve ter sua própria conta e ter quantos personagens quiser, podendo jogar com apenas um por vez, na criação do personagem o usuário deve informar todas as **CARACTERÍSTICAS DO PERSONAGEM**, todos personagens começam com os mesmos **ATRITUTOS BASE**, que logo em seguida serão modificados de acordo com a classe e raça que o usuário escolher, de acordo com os **ATRIBUTOS BÔNUS** de cada classe, junto a isso o usuário poderá escolher também um kit de **ITENS INICIAIS**, as opções de itens irão variar de acordo com a classe que o jogador escolher. Cada vez que o personagem subir de nível ele poderá melhorar um de seus atributos. Cada jogador terá um tier, que será definido de acordo com o nível do personagem podendo variar, de acordo com os **TIERS RANK**, este rank irá definir também quais itens que o usuário pode ou não usar, logo, cada item também terá seu respectivo rank, de acordo com sua raridade, seus atributos...

## CARACTERISTICAS DO PERSONAGEM
ID: identificação única do personagem, não será usado na parte visual do jogo, apenas para referenciar o jogador em questão no banco de dados, relação item -> personagem... (será o "nome" do jogador no back-end e BD)

Nome: nome do personagem, esse sim será utilizado para futuro uso na parte visual do jogo.

Vida: será dividido em dois atributos, vida_max, referente a vida total que o personagem possui (não será alterado toda hora), e vida_atual, referente a vida que o personagem naquele exato momento do jogo (será alterado a quase todo momento, sempre que sofrer algum tipo de dano ou cura), quando zerado (personagem morreu) não há como restaurar (renascer), com isso todo o progresso daquele personagem é perdido ficando disponível apenas suas estatísticas, será ganho 1 de vida a cada 5 turnos (característica inicial padrão para todos os personagens, podendo melhorar futuramente) ou através de itens, poções...

Mana: será dividido em dois atributos, mana_max, referente a vida total que o personagem possui (não será alterado toda hora), e mana_atual, referente a vida que o personagem naquele exato momento do jogo (será alterado a quase todo momento, sempre que o usuário utilizar poderes e certas habilidades), certos personagens, dependendo da classe, poderão não ter mana (podendo adquirir com o decorrer do jogo), será ganho 1 de mana por turno (característica inicial padrão para quase todos os personagens, podendo ter alterações futuramente) ou através de itens, poções...

Força: atributo que irá influenciar muitas coisas no jogo, como por exemplo o dano que o personagem irá dar, a chance dele de abrir uma porta, dentre outras jogabilidades. Todos jogadores vão começar com uma força padrão, que será alterada de acordo com as escolhas do personagem.

Poder: atributo que vai decidir o dano que o personagem irá dar com uma habilidade mágica ou feitiço, irá influenciar também sua chance de conjurar magias e feitiços, e algumas outras jogabilidades. Todos jogadores vão começar com um quantidade de poder padrão, exceto certas classes, que podem ter ter certas modificações.

Armadura: atributo que vai ajudar o personagem a se defender de ataques físicos (ataques com base na força/dano), a armadura do personagem vai bloquear uma porcentagem do dano inimigo (calculo feito para evitar 100% de redução de dano: Redução de Dano = Armadura / (Armadura + Constante), constante sendo um número inteiro positivo)

MR(resistencia_magica): atributo que vai ajudar o personagem a se defender de ataques mágicos (ataques com base no poder ou sendo feitos com poções, mágias...), o MR do personagem vai bloquear uma porcentagem do dano mágico do inimigo (calculo feito para evitar 100% de redução de dano: Redução de Dano = MR/ (MR + Constante), constante sendo um número inteiro positivo)

## ATRIBUTOS BASE
Vida: 100
Mana: 100
Força: 10
Poder:
Armadura:
MR:

## ATRIBUTOS BÔNUS

## ITENS INICIAIS

## TIERS RANK

