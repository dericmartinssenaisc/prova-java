# ⚔️ Dungeon Quest — Atividades de Fixação
### Aula 07 · Classes e Objetos · Programação Orientada a Objetos em Java

---

> **Curso:** Técnico em Desenvolvimento de Sistemas  
> **Unidade Curricular:** Programação de Aplicativos  
> **Projeto Base:** Dungeon Quest RPG  
> **IDE:** IntelliJ IDEA · **Linguagem:** Java  

---

## 📋 Antes de Começar

O código base do jogo já deve estar funcionando no seu IntelliJ com os quatro arquivos abaixo. Se ainda não tiver, peça ao professor ou clone o repositório do projeto.

```
DungeonQuest/
└── src/
    ├── Heroi.java
    ├── Monstro.java
    ├── Batalha.java
    └── Main.java
```

Cada atividade é **independente** — você pode desenvolvê-las em qualquer ordem. Mas se fizer todas, a Atividade 02 depende da classe `Item` e a Atividade 03 modifica `Heroi.java`, então planeje antes de começar.

---

## 🗺️ Visão Geral das Atividades

| # | Título | Nível | Conceito Principal | Pontos |
|:-:|--------|:-----:|-------------------|:------:|
| [01](#-atividade-01--novo-monstro-na-dungeon) | Novo Monstro na Dungeon | ⭐ Fácil | Instanciação de Objetos | 2,0 |
| [02](#-atividade-02--sistema-de-inventário) | Sistema de Inventário | ⭐⭐ Médio | ArrayList + Composição | 3,0 |
| [03](#-atividade-03--sistema-de-níveis-do-herói) | Sistema de Níveis do Herói | ⭐⭐⭐ Difícil | Encapsulamento + Lógica | 3,0 |
| [04](#-atividade-04--refatoração--classe-personagem-base) | Refatoração: Classe Personagem Base | 🏆 Desafio | Preparação para Herança | 2,0 |

**Total: 10,0 pontos**

---

## 📦 O que Entregar

Para **cada atividade** que você fizer, envie:

1. **Arquivo(s) `.java`** modificados ou criados
2. **Print do terminal** mostrando a funcionalidade rodando
3. **Comentários no código** identificando o que você adicionou (`// novo`)

> Compacte a pasta `src/` inteira em um `.zip` e submeta no AVA com o nome:  
> `A07_NomeCompleto_Turma.zip`

---
---

## ⭐ Atividade 01 — Novo Monstro na Dungeon

**Nível:** Fácil · **Pontos:** 2,0 · **Conceito:** Instanciação de Objetos

---

### 📖 O que você vai praticar

Criar novos **objetos** a partir de uma classe já existente. Você vai perceber que a classe `Monstro` é genérica o suficiente para representar qualquer inimigo — basta passar os valores certos no construtor.

> 💡 **Conceito-chave:** Uma classe é o molde. Você pode criar quantos objetos quiser a partir do mesmo molde, cada um com valores diferentes. Isso é o poder da reutilização em POO.

---

### 🎯 O que fazer

A dungeon atual tem três monstros: Goblin, Orc Guerreiro e Dragão Negro. Sua missão é adicionar **pelo menos dois novos tipos de monstros** na sequência de batalhas.

---

### 🔍 Entendendo o Construtor de Monstro

Antes de criar, entenda o que cada parâmetro significa:

```java
new Monstro(nome, emoji, vida, ataque, defesa, xpRecompensa)
//           ↑      ↑     ↑      ↑       ↑           ↑
//         String String  int    int     int          int
```

| Parâmetro | O que define | Exemplo |
|-----------|-------------|---------|
| `nome` | Nome do monstro exibido no jogo | `"Vampiro"` |
| `emoji` | Ícone visual no terminal | `"🧛"` |
| `vida` | Pontos de vida iniciais | `80` |
| `ataque` | Dano base por turno | `22` |
| `defesa` | Redução de dano recebido | `7` |
| `xpRecompensa` | XP que o herói ganha ao vencer | `60` |

---

### 📄 Passo a Passo

**Passo 1 —** Abra `Main.java` e localize o array de monstros:

```java
Monstro[] monstros = {
    new Monstro("Goblin",        "👺",  40,  12,  2,  20),
    new Monstro("Orc Guerreiro", "👹",  70,  18,  5,  40),
    new Monstro("Dragão Negro",  "🐉", 120,  28, 10, 100)
};
```

**Passo 2 —** Adicione seus novos monstros no array. Você pode inserir em qualquer posição — o jogo percorre todos em sequência.

**Passo 3 —** Use a tabela de balanceamento abaixo para definir os atributos de forma coerente:

| Dificuldade | Vida | Ataque | Defesa | XP | Quando usar |
|:-----------:|:----:|:------:|:------:|:--:|-------------|
| 🟢 Fácil | 30–50 | 10–14 | 0–3 | 15–30 | Começo da dungeon |
| 🟡 Médio | 60–90 | 15–22 | 4–7 | 35–65 | Meio da dungeon |
| 🔴 Difícil | 100–140 | 23–30 | 8–12 | 70–100 | Final da dungeon |
| 💀 Chefe | 150–200 | 30–40 | 12–18 | 120–200 | Boss final |

---

### 💡 Sugestões de Novos Monstros

Use como base ou crie os seus próprios — o que importa é que os atributos façam sentido dentro do equilíbrio do jogo:

```java
new Monstro("Vampiro",       "🧛", 80,  22,  7,  60)  // médio
new Monstro("Esqueleto",     "💀", 50,  15,  3,  30)  // fácil
new Monstro("Troll",         "👾", 110, 20, 12,  75)  // alto HP, alta defesa
new Monstro("Zumbi",         "🧟", 60,  14,  2,  25)  // fácil, bom para warmup
new Monstro("Golem de Pedra","🗿", 160, 25, 16, 130)  // chefe alternativo
new Monstro("Lich",          "☠️", 140, 32,  8, 115)  // alto ataque, fraca defesa
```

---

### ✅ O que entregar

- [ ] `Main.java` com o array atualizado (mínimo 2 novos monstros)
- [ ] Print do terminal mostrando batalha contra pelo menos 1 dos novos monstros
- [ ] Comentário `// novo monstro` nas linhas que você adicionou

---

### 📊 Critérios de Avaliação

| Critério | Peso | O que será observado |
|----------|:----:|---------------------|
| Criação dos objetos | 1,0 pt | Mínimo 2 novos monstros com `new Monstro(...)` e atributos coerentes |
| Integração no jogo | 0,5 pt | Monstros presentes no array e funcionando no fluxo de batalha |
| Comentários no código | 0,5 pt | Linhas novas identificadas com comentário explicativo |

---
---

## ⭐⭐ Atividade 02 — Sistema de Inventário

**Nível:** Médio · **Pontos:** 3,0 · **Conceito:** ArrayList + Composição

---

### 📖 O que você vai praticar

Dois conceitos novos combinados:

- **`ArrayList`** — lista dinâmica que cresce e diminui conforme necessário
- **Composição** — o objeto `Heroi` passa a conter uma coleção de objetos `Item`

> 💡 **Conceito-chave:** Composição é quando um objeto "tem" outros objetos como parte de si. Um `Heroi` tem um inventário de `Item`. Um pedido tem produtos. Um carro tem um motor. Objetos colaboram entre si.

---

### 🎯 O que fazer

Criar a classe `Item`, adicionar um inventário na classe `Heroi` usando `ArrayList<Item>`, e atualizar a classe `Batalha` para oferecer a opção de usar itens durante o combate.

---

### 📚 Conceito: ArrayList

```java
// Array comum — tamanho FIXO
Item[] inventario = new Item[5]; // nunca passa de 5 itens

// ArrayList — tamanho DINÂMICO
ArrayList<Item> inventario = new ArrayList<>(); // cresce conforme necessário
```

**Principais métodos que você vai usar:**

```java
inventario.add(item)    // adiciona item ao final da lista
inventario.get(i)       // acessa o item na posição i (começa em 0)
inventario.remove(i)    // remove o item na posição i
inventario.size()       // quantidade atual de itens
inventario.isEmpty()    // retorna true se a lista estiver vazia
```

> ⚠️ Não esqueça o import no topo do arquivo: `import java.util.ArrayList;`

---

### 📄 Passo a Passo

#### Passo 1 — Criar a classe `Item.java`

Crie um arquivo novo chamado `Item.java` com a estrutura abaixo. Os trechos com `{ ... }` você deve implementar:

```java
public class Item {
    private String nome;
    private String tipo;   // "cura" ou "ataque"
    private int    valor;  // quanto cura (ou bônus de dano)

    // Construtor
    public Item(String nome, String tipo, int valor) {
        // preencha aqui
    }

    // Aplica o efeito do item no herói passado como parâmetro
    public void usar(Heroi heroi) {
        if (tipo.equals("cura")) {
            // chame heroi.usarPocao() ou aplique a cura diretamente
            // exiba uma mensagem informando que o item foi usado
        }
    }

    // Retorna descrição formatada. Ex: "Poção Grande [cura +50]"
    public String getDescricao() {
        return nome + " [" + tipo + " +" + valor + "]";
    }

    // Getters
    public String getNome()  { return nome; }
    public String getTipo()  { return tipo; }
    public int    getValor() { return valor; }
}
```

---

#### Passo 2 — Adicionar o inventário em `Heroi.java`

Adicione os três novos métodos abaixo na classe `Heroi`. Os trechos com `// implemente` são por sua conta:

```java
// Novo atributo — adicione junto com os outros atributos privados
private ArrayList<Item> inventario = new ArrayList<>();

// Novo método 1: adicionar item
public void adicionarItem(Item item) {
    inventario.add(item);
    System.out.println("  🎒 " + item.getNome() + " adicionado ao inventário!");
}

// Novo método 2: listar itens com índice
public void listarInventario() {
    if (inventario.isEmpty()) {
        System.out.println("  🎒 Inventário vazio.");
        return;
    }
    System.out.println("  🎒 Inventário:");
    for (int i = 0; i < inventario.size(); i++) {
        System.out.println("     [" + (i + 1) + "] " + inventario.get(i).getDescricao());
    }
}

// Novo método 3: usar item pelo índice
public boolean usarItem(int indice) {
    if (indice < 0 || indice >= inventario.size()) {
        System.out.println("  ❌ Item inválido!");
        return false;
    }
    Item item = inventario.get(indice);
    item.usar(this);          // aplica o efeito no próprio herói
    inventario.remove(indice); // remove da lista após uso
    return true;
}
```

---

#### Passo 3 — Atualizar o menu em `Batalha.java`

No método `turnoHeroi()`, adicione a opção `[3]`:

```java
private void turnoHeroi() {
    System.out.println("\n  O que " + heroi.getNome() + " faz?");
    System.out.println("  [1] Atacar");
    System.out.println("  [2] Usar Poção (" + heroi.getPocoes() + " restantes)");
    System.out.println("  [3] Usar Item do Inventário");  // ← novo
    System.out.print("  Escolha: ");

    int escolha = lerEscolha();

    switch (escolha) {
        case 1:
            // ... código existente de ataque
            break;
        case 2:
            // ... código existente de poção
            break;
        case 3:                          // ← novo caso
            heroi.listarInventario();
            System.out.print("  Qual item (número)? ");
            int idx = lerEscolha() - 1;  // -1 porque a lista começa em 0
            heroi.usarItem(idx);
            break;
        default:
            System.out.println("  ❓ Opção inválida — turno perdido!");
    }
}
```

---

#### Passo 4 — Dar itens iniciais ao herói em `Main.java`

Após criar o herói, adicione itens ao inventário para testar:

```java
Heroi heroi = new Heroi(nomeHeroi, 100, 20, 5);

// Dando itens iniciais
heroi.adicionarItem(new Item("Poção Pequena",  "cura", 20));
heroi.adicionarItem(new Item("Poção Grande",   "cura", 50));
heroi.adicionarItem(new Item("Erva Medicinal", "cura", 15));
```

---

### 🏅 Desafio Extra (não obrigatório)

Após cada vitória em batalha, sorteie um item de recompensa e dê ao herói antes da próxima batalha:

```java
// Sugestão de sorteio simples
int sorteio = (int)(Math.random() * 3);
if (sorteio == 0) heroi.adicionarItem(new Item("Poção Pequena",  "cura", 20));
if (sorteio == 1) heroi.adicionarItem(new Item("Poção Grande",   "cura", 50));
if (sorteio == 2) heroi.adicionarItem(new Item("Erva Medicinal", "cura", 15));
```

---

### ✅ O que entregar

- [ ] `Item.java` completo e funcional
- [ ] `Heroi.java` com os 3 novos métodos (`adicionarItem`, `listarInventario`, `usarItem`)
- [ ] `Batalha.java` com a opção `[3]` no menu do turno
- [ ] `Main.java` dando itens ao herói na inicialização
- [ ] Print do terminal mostrando o menu com item e o efeito aplicado

---

### 📊 Critérios de Avaliação

| Critério | Peso | O que será observado |
|----------|:----:|---------------------|
| Classe `Item` | 0,8 pt | Construtor, atributos `private`, getters e `usar(Heroi)` implementados corretamente |
| Inventário no `Heroi` | 0,8 pt | `ArrayList<Item>` declarado; os 3 métodos com validação funcionando |
| Integração em `Batalha` | 0,8 pt | Opção `[3]` no menu: lista itens, recebe escolha e aplica efeito |
| Testes e print | 0,6 pt | Print mostrando a funcionalidade rodando sem erros |

---
---

## ⭐⭐⭐ Atividade 03 — Sistema de Níveis do Herói

**Nível:** Difícil · **Pontos:** 3,0 · **Conceito:** Encapsulamento + Lógica de Progressão

---

### 📖 O que você vai praticar

Encapsulamento avançado: a lógica de progressão do personagem fica **completamente dentro** da classe `Heroi`. Quem chama `heroi.ganharXp(50)` não precisa saber que uma verificação de nível acontece automaticamente por baixo dos panos.

> 💡 **Conceito-chave:** Encapsulamento não é só sobre `private`. É sobre esconder a complexidade. O `Main` não sabe como o nível funciona — ele só chama `ganharXp()` e o herói cuida do resto.

---

### 🎯 O que fazer

Implementar um sistema onde o herói evolui automaticamente ao acumular XP suficiente, ganhando melhorias nos atributos a cada nível.

---

### 📐 Regras do Sistema de Níveis

**Fórmula do XP necessário:**

```
xpParaSubir = nivelAtual × 100
```

| De → Para | XP necessário | Vida Máx. + | Ataque + | Defesa + | Poções + |
|:---------:|:-------------:|:-----------:|:--------:|:--------:|:--------:|
| 1 → 2 | 100 XP | +20 | +5 | +2 | +1 |
| 2 → 3 | 200 XP | +25 | +7 | +3 | +1 |
| 3 → 4 | 300 XP | +30 | +10 | +4 | +1 |
| N → N+1 | N × 100 XP | à sua escolha | à sua escolha | à sua escolha | +1 |

> Os bônus dos níveis 3 e 4 em diante são sugeridos. Você pode ajustar os valores desde que a progressão faça sentido e esteja documentada com comentário.

---

### 📄 Passo a Passo

#### Passo 1 — Adicionar o atributo `nivel` em `Heroi.java`

Junto com os outros atributos privados, adicione:

```java
private int nivel = 1; // começa no nível 1
```

E crie o getter (sem setter — ninguém de fora muda o nível diretamente):

```java
public int getNivel() { return nivel; }
```

---

#### Passo 2 — Criar o método `verificarNivel()` (private)

Este método é **privado** — só o próprio herói o chama. Ele verifica se o XP acumulado é suficiente para subir de nível e, caso positivo, aplica todos os bônus:

```java
private void verificarNivel() {
    int xpNecessario = nivel * 100; // fórmula: nível atual × 100

    if (xp >= xpNecessario) {
        nivel++;

        // Aplicar bônus de atributos
        ataque     += 5;
        defesa     += 2;
        vidaMaxima += 20;
        vidaAtual  += 20;  // cura parcial ao subir de nível
        pocoes     += 1;   // ganha uma poção extra

        // Garantir que a vida não passe do máximo
        if (vidaAtual > vidaMaxima) vidaAtual = vidaMaxima;

        // Exibir mensagem de Level Up
        System.out.println("\n  ✨✨✨ LEVEL UP! ✨✨✨");
        System.out.println("  " + nome + " chegou ao Nível " + nivel + "!");
        System.out.println("  ⚔️  Ataque +5  |  🛡️  Defesa +2  |  ❤️  Vida +20  |  🧪 +1 Poção");
    }
}
```

---

#### Passo 3 — Chamar `verificarNivel()` dentro de `ganharXp()`

O método `ganharXp()` já existe no seu `Heroi.java`. Adicione apenas a última linha:

```java
public void ganharXp(int quantidade) {
    xp += quantidade;
    System.out.println("  ⭐ +" + quantidade + " XP! (Total: " + xp + ")");
    verificarNivel(); // ← adicione esta linha
}
```

> 💡 **Por que isso é encapsulamento?**  
> O `Main` chama apenas `heroi.ganharXp(50)`. Ele não sabe que a verificação de nível acontece. Se você mudar a fórmula de XP, só mexe em `Heroi.java` — nenhum outro arquivo precisa mudar.

---

#### Passo 4 — Exibir o nível no `exibirStatus()`

No método `exibirStatus()` de `Heroi.java`, adicione a linha do nível:

```java
public void exibirStatus() {
    System.out.println("\n🦸 " + nome);
    System.out.println("   🏅 Nível:  " + nivel);  // ← adicione esta linha
    System.out.println("   ❤️  Vida:   " + vidaAtual + "/" + vidaMaxima);
    System.out.println("   ⚔️  Ataque: " + ataque);
    System.out.println("   🛡️  Defesa: " + defesa);
    System.out.println("   🧪 Poções: " + pocoes);
    System.out.println("   ⭐ XP:     " + xp);
}
```

---

#### Passo 5 — Testar sem jogar todas as batalhas

Para validar sem precisar jogar o jogo inteiro, adicione temporariamente no `Main.java` logo após criar o herói (remova depois de testar):

```java
// TESTE TEMPORÁRIO — remova depois de validar
heroi.ganharXp(60);   // total: 60 XP → não sobe (precisa de 100)
heroi.ganharXp(50);   // total: 110 XP → LEVEL UP para nível 2!
heroi.exibirStatus();

heroi.ganharXp(100);  // total: 210 XP → não sobe (precisa de 200 para ir ao 3)
heroi.ganharXp(50);   // total: 260 XP → LEVEL UP para nível 3!
heroi.exibirStatus();
```

A saída esperada:

```
  ⭐ +60 XP! (Total: 60)
  ⭐ +50 XP! (Total: 110)

  ✨✨✨ LEVEL UP! ✨✨✨
  Aragorn chegou ao Nível 2!
  ⚔️  Ataque +5  |  🛡️  Defesa +2  |  ❤️  Vida +20  |  🧪 +1 Poção

🦸 Aragorn
   🏅 Nível:  2
   ❤️  Vida:   100/120
   ...
```

---

### ✅ O que entregar

- [ ] `Heroi.java` com: atributo `nivel`, getter `getNivel()`, método `verificarNivel()` (private) e `ganharXp()` chamando `verificarNivel()`
- [ ] `exibirStatus()` exibindo o nível
- [ ] Print do terminal mostrando o Level Up acontecendo (via jogo ou simulação)
- [ ] Comentário explicando a fórmula de XP que você usou

---

### 📊 Critérios de Avaliação

| Critério | Peso | O que será observado |
|----------|:----:|---------------------|
| Atributo e getter | 0,5 pt | `nivel` declarado como `private`, getter público criado |
| Método `verificarNivel` | 1,0 pt | Fórmula correta, bônus aplicados, vida não ultrapassa o máximo |
| Integração em `ganharXp` | 0,8 pt | `verificarNivel()` chamado automaticamente, Level Up exibido |
| Exibição do nível | 0,4 pt | `exibirStatus()` mostra o nível atual |
| Testes e print | 0,3 pt | Print com Level Up visível |

---
---

## 🏆 Atividade 04 — Refatoração: Classe Personagem Base

**Nível:** Desafio · **Pontos:** 2,0 · **Conceito:** Preparação para Herança

---

### 📖 O que você vai praticar

Analisar código duplicado, identificar o problema e propor a solução usando uma **classe base comum**. Esta atividade é uma ponte para o próximo tema da disciplina: **Herança**.

> 💡 **Princípio DRY — Don't Repeat Yourself:**  
> "Cada pedaço de conhecimento deve ter uma representação única dentro de um sistema."  
> Se você escreveu o mesmo código em dois lugares, algo pode ser reorganizado.

---

### 🎯 O que fazer

Identificar o que `Heroi` e `Monstro` têm em comum e criar uma classe `Personagem` que centralize esse código compartilhado.

---

### 📄 Parte A — Análise Comparativa (Obrigatório)

Abra `Heroi.java` e `Monstro.java` lado a lado no IntelliJ (`Window → Editor Tabs → Split Vertically`) e preencha a tabela abaixo identificando cada elemento:

| Atributo / Método | Em `Heroi`? | Em `Monstro`? | Situação |
|-------------------|:-----------:|:-------------:|---------|
| `nome` (String) | ✅ Sim | ✅ Sim | 🟢 Igual nos dois — candidato à classe base |
| `vida` / `vidaAtual` (int) | ✅ Sim | ✅ Sim | 🟡 Lógica parecida, nomes diferentes |
| `ataque` (int) | ✅ Sim | ✅ Sim | 🟢 Igual nos dois |
| `defesa` (int) | ✅ Sim | ✅ Sim | 🟢 Igual nos dois |
| `pocoes` (int) | ✅ Sim | ❌ Não | 🔵 Exclusivo do Heroi |
| `xp` (int) | ✅ Sim | ❌ Não | 🔵 Exclusivo do Heroi |
| `xpRecompensa` (int) | ❌ Não | ✅ Sim | 🟣 Exclusivo do Monstro |
| `emoji` (String) | ❌ Não | ✅ Sim | 🟣 Exclusivo do Monstro |
| `receberDano(int)` | ✅ Sim | ✅ Sim | 🟡 Lógica quase idêntica |
| `atacar()` | ✅ Sim | ✅ Sim | 🟡 Lógica quase idêntica |
| `estaVivo()` | ✅ Sim | ✅ Sim | 🟢 Idêntico nos dois |
| `exibirStatus()` | ✅ Sim | ✅ Sim | 🟡 Diferente — dados exibidos variam |

> **Sua tarefa:** Escreva um comentário no topo de `Personagem.java` explicando com suas próprias palavras o que você identificou. O que faz sentido mover para a classe base? O que deve continuar em cada classe separada?

---

### 📄 Parte B — Criar `Personagem.java` (Obrigatório)

Crie o arquivo `Personagem.java` com os atributos e métodos que `Heroi` e `Monstro` têm em comum:

```java
public class Personagem {

    // protected = acessível na própria classe E nas subclasses (filhas)
    // Diferente de private, que só a própria classe acessa
    protected String nome;
    protected int    vida;
    protected int    ataque;
    protected int    defesa;

    // Construtor da classe base
    public Personagem(String nome, int vida, int ataque, int defesa) {
        this.nome   = nome;
        this.vida   = vida;
        this.ataque = ataque;
        this.defesa = defesa;
    }

    // Métodos comuns — mesma lógica para Heroi e Monstro
    public int atacar() {
        int variacao = (int)(Math.random() * 10) - 5;
        return ataque + variacao;
    }

    public void receberDano(int dano) {
        int danoReal = dano - defesa;
        if (danoReal < 1) danoReal = 1;
        vida -= danoReal;
        if (vida < 0) vida = 0;
        System.out.println("  💥 " + nome + " recebeu " + danoReal + " de dano!");
    }

    public boolean estaVivo() {
        return vida > 0;
    }

    // Getters básicos
    public String getNome() { return nome; }
    public int    getVida() { return vida; }
}
```

> ⚠️ **Atenção — `protected` vs `private`**  
> Quando `Heroi` herdar de `Personagem` (próxima aula), ela precisará acessar `nome`, `vida`, etc.  
> `private` bloquearia esse acesso. `protected` permite que as subclasses acessem.

---

> 📌 **Importante:** Por enquanto, `Heroi.java` e `Monstro.java` continuam com seu código completo e independente. A classe `Personagem` é criada como preparação. Na **Aula 08** você vai usar `extends` para conectar tudo.

---

### 📄 Parte C — Reflexão Escrita (Obrigatório)

Responda as três perguntas abaixo. Você pode colocar as respostas como comentários no topo de `Personagem.java` ou em um arquivo `reflexao.txt` separado.

**Pergunta 1:**  
Se `Heroi extends Personagem` (ou seja, `Heroi` herda de `Personagem`), quais linhas de `Heroi.java` poderiam ser removidas sem perda de funcionalidade? Liste pelo menos 4 exemplos concretos (atributos ou métodos).

**Pergunta 2:**  
Qual é a vantagem de ter o método `receberDano()` em um único lugar (`Personagem`) em vez de copiado em `Heroi` e `Monstro`? Dê um exemplo de situação onde ter o código duplicado causaria um problema real.

**Pergunta 3:**  
Por que o método `exibirStatus()` provavelmente ainda precisaria existir separadamente em `Heroi` e `Monstro`, mesmo depois de implementar a herança?

---

### ✅ O que entregar

- [ ] `Personagem.java` com a estrutura da classe base (`protected`, construtor, métodos comuns)
- [ ] Comentário no topo de `Personagem.java` explicando sua análise comparativa
- [ ] Respostas das 3 perguntas de reflexão (no arquivo ou em `reflexao.txt`)
- [ ] Print do terminal mostrando o jogo ainda rodando normalmente (`Heroi` e `Monstro` intactos)

---

### 📊 Critérios de Avaliação

| Critério | Peso | O que será observado |
|----------|:----:|---------------------|
| Classe `Personagem` | 0,8 pt | Atributos com `protected`, construtor, métodos comuns corretamente implementados |
| Análise comparativa | 0,5 pt | Comentário identificando o que é comum, exclusivo de cada classe e candidato à classe base |
| Reflexão escrita | 0,7 pt | As 3 perguntas respondidas com raciocínio claro sobre reutilização e design |

---
---

## 🔮 Próxima Aula — Herança

Na **Aula 08** vamos dar o próximo passo: usar a palavra-chave `extends` para conectar `Heroi` e `Monstro` à classe `Personagem`. Você vai ver como o código fica mais limpo, como classes filhas podem sobrescrever comportamentos da classe pai, e vamos criar novas subclasses como `Guerreiro` e `Arqueiro`, cada um com suas habilidades especiais.

```java
// Prévia do que vem por aí...

public class Guerreiro extends Heroi {
    public Guerreiro(String nome) {
        super(nome, 130, 22, 10); // chama o construtor de Heroi
    }

    public int ataquePoderoso() {
        System.out.println("🔥 GOLPE DEVASTADOR!");
        return getAtaque() * 2;   // dobro do dano
    }
}
```

---

<div align="center">

**⚔️ Dungeon Quest — Programação de Aplicativos**  
Técnico em Desenvolvimento de Sistemas · Aula 07

</div>