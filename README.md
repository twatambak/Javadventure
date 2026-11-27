# Javadventure

RPG simples em **Java (Swing)**, feito como projeto final da disciplina de Programação Orientada a Objetos, em 2018, por Thiago L. Watambak e Matheus Bencke.

O jogador cria uma conta, escolhe um personagem, compra equipamentos na loja e enfrenta monstros em batalhas por turnos.

## Recursos

- Login e registro de usuários, salvos em `RegistroUsuarios.txt`.
- Criação e seleção de personagem, com 8 visuais.
- Inventário com arma, elmo, peitoral e grevas. Cada peça muda os atributos.
- Loja com vendedor.
- Batalha por turnos contra monstros, lidos de `Monstros.txt`.
- Tela de status e mapa do mundo.

## Como rodar

1. Abra a pasta no **NetBeans**, que já reconhece o projeto (`nbproject/`).
2. Rode a classe `Presentation.Main`.

Também dá para compilar com o Ant (`ant run`), pelo `build.xml`. Os arquivos `.txt` de itens e monstros e as fontes precisam estar na pasta de trabalho.

## Arquitetura

O código segue as camadas pedidas na disciplina:

| Pacote | Papel |
|---|---|
| `Presentation` | Telas Swing (`.form` do NetBeans) |
| `Business` | `BusinessFacade`, a fachada entre telas e dados |
| `DAO` | Acesso a dados (`DAOInterface`, `DAOMemory`) |
| `EDA` | Entidades: `Personagem`, `Monstro`, `Arma`, `Armadura`, `Batalha`, `Loja`… |

Os itens ficam em arquivos de texto (`Armas.txt`, `Elmos.txt`, `Peitorais.txt`, `Grevas.txt`).

## Licença

GPL-3.0. Algumas imagens e a música foram usadas só para fins acadêmicos e pertencem aos seus autores.
