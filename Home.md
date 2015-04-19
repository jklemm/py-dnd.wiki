# py-dnd wiki

I'll write the specs and roadmad of the project here.

### Sobre o jogo Dungeon and Dragons 4.0

Pra quem não conhece ou quer conhecer mais:

- [Dungeon and Dragons na Wikipedia](http://pt.wikipedia.org/wiki/Dungeons_%26_Dragons)
- [Wikia em Inglês sobre o jogo](http://dnd4.wikia.com/wiki/D%26D4_Wiki)

### Roadmap de Implementação

Pretendo implementar no início somente as regras básicas do jogo, para progredir de modo correto.

A ideia de criar este jogo é principalmente utilizar a técnica de desenvolvimento [TDD](https://www.google.com.br/search?q=TDD) (Orientado a Testes).

Além do TDD, para manter uma boa organização e baixo acoplamento, será utilizado a ideia de arquitetura [The Clean Architecture](http://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html) proposta por Uncle Bob.

A ordem lógica a ser seguida para implementar é a seguinte:

#### Casos de Uso
1. Criar Lógica dos Dados D20
2. Criar Personagem
3. Criar Perícias,
3. Criar Monstros
4. Criar Lógica de Batalha 

### Personagem

O Personagem consiste dos seguintes atributos:

#### Valores de Atributos

- `Força`: Indica a potência física do personagem. É importante para a maioria dos personagens que se engaja diretamente em combate.

- `Constituição`: Representa a saúde, vigor e energia vital do personagem.  Qualquer personagem se beneficia de um alto valor de Constituição.

- `Destreza`: Representa a coordenação, a pontaria, a agilidade, os reflexos e o equilíbrio do personagem.

- `Inteligência`: Define a velocidade de aprendizado e raciocínio do personagem.

- `Sabedoria`: Representa o bom senso, a percepção, a disciplina e a empatia do personagem.  O valor de Sabedoria é utilizado para perceber detalhes, pressentir ameaças e analisar as outras pessoas.

- `Carisma`: Demonstra a força da personalidade, da persuasão, da liderança e da atração física do personagem.

### Raça

A raça do personagem trará diversas vantagens raciais a seu herói.

- `Draconato`: Guerreiros orgulhosos e honrados, nascidos do sangue de um deus dragão ancestral.
> +2 em Força
> +2 em Carisma

- `Humano`: Ambiciosos, determinados e pragmáticos - uma raça de heróis, e também de vilões.
> +2 num valor de atributo à escolha do jogador

- `Elfo`: Arqueiros ágeis e cautelosos que vagam livremente pelos ermos e florestas.
```
+2 em Destreza
+2 em Sabedoria
```

- `Halfling`: Nômades velozes e engenhosos, de estatura pequena, mas grande coragem.
> +2 em Destreza
> +2 em Carisma

### Classes

A classe do personagem representa o treinamento ou profissão do personagem e é sua maior fonte de habilidades.

- `Guerreiro`: É muito resistente e possui uma habilidade excepcional para restringir os inimigos em combate corporal.
```
Pontos de Vida no 1° nível: 15 + valor de Constituição
Pontos de Vida por Nível: 6
Pulsos de Cura por Dia: 9 + modificador de Constituição
```

- `Patrulheiro`:
- `Ladino`: 
- `Mago`:
