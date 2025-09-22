... é um RPG de turno, onde cada pessoa deve ter sua própria conta e pode criar quantos personagens quiser, podendo jogar com apenas um por vez. Na criação do personagem, o usuário deve informar todas as CARACTERÍSTICAS DO PERSONAGEM. Todos os personagens começam com os mesmos ATRIBUTOS BASE, que serão modificados de acordo com a classe e a raça escolhidas, seguindo os ATRIBUTOS BÔNUS de cada classe. Além disso, o usuário poderá escolher um kit de ITENS INICIAIS, cujas opções variam de acordo com a classe do personagem.

Cada vez que o personagem subir de nível, ele poderá melhorar um de seus atributos. Cada jogador terá um tier, definido de acordo com o nível do personagem e os TIERS RANK. Esse rank também determina quais itens o jogador pode ou não usar; cada item terá seu respectivo rank, de acordo com sua raridade e atributos.

CARACTERÍSTICAS DO PERSONAGEM

ID: identificação única do personagem. Não será usada na parte visual do jogo, servindo apenas para referenciar o jogador no banco de dados e para relações item → personagem (será o "nome" do jogador no back-end e no banco de dados).

Nome: nome do personagem, que será usado na parte visual do jogo.

Vida: dividida em dois atributos:

vida_max: vida total que o personagem possui (não é alterada constantemente).

vida_atual: vida do personagem em um determinado momento do jogo (alterada quase sempre, ao sofrer dano ou receber cura). Quando chega a zero, o personagem morre e não há como renascer, perdendo todo o progresso, ficando disponíveis apenas suas estatísticas. A cada 5 turnos, o personagem ganha 1 ponto de vida (característica inicial padrão, que pode ser melhorada futuramente) ou por meio de itens e poções.

Mana: dividida em dois atributos:

mana_max: quantidade total de mana (não é alterada constantemente).

mana_atual: mana do personagem no momento do jogo, alterada sempre que o usuário usa poderes ou habilidades. Alguns personagens podem não ter mana inicialmente, podendo adquiri-la durante o jogo. A cada turno, o personagem ganha 1 ponto de mana (característica inicial padrão para quase todos os personagens, podendo variar futuramente) ou através de itens e poções.

Força: atributo que influencia várias ações no jogo, como o dano causado, a chance de abrir portas, entre outras jogabilidades. Todos os jogadores começam com um valor padrão de força, que será alterado de acordo com as escolhas de classe e raça.

Poder: determina o dano causado por habilidades mágicas ou feitiços e influencia a chance de conjurar magias, além de outras jogabilidades. Todos os jogadores começam com um valor padrão de poder, exceto certas classes, que podem ter modificações.

Armadura: ajuda o personagem a se defender de ataques físicos (baseados em força/dano). A armadura bloqueia uma porcentagem do dano inimigo, calculada para evitar 100% de redução:

Redu
c
¸
a
˜
o de Dano
=
Armadura
Armadura + Constante
Redu
c
¸
	​

a
˜
o de Dano=
Armadura + Constante
Armadura
	​


Onde a constante é um número inteiro positivo.

MR (Resistência Mágica): ajuda a defender contra ataques mágicos (baseados em poder ou em efeitos de poções/magias). O cálculo da redução de dano mágico é similar ao da armadura:

Redu
c
¸
a
˜
o de Dano
=
MR
MR + Constante
Redu
c
¸
	​

a
˜
o de Dano=
MR + Constante
MR
	​
