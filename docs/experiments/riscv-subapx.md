# Experimento local: instrução RISC-V `sub.apx`

> **Status:** protótipo local, com teste funcional aprovado para `riscv64`
> (XLEN 64). Este documento registra o experimento no repositório CA_QEMU; não
> é uma contribuição ao QEMU upstream. Consulte a
> [política de proveniência do QEMU](https://gitlab.com/qemu-project/qemu/-/blob/master/docs/devel/code-provenance.rst)
> antes de preparar qualquer contribuição ao projeto.

## Objetivo

Adicionar ao clone de trabalho do QEMU uma instrução customizada que executa
uma subtração aproximada usando portas lógicas representadas por operações TCG.
O código-fonte do QEMU não é copiado para este repositório; os caminhos citados
abaixo são relativos ao clone de trabalho do QEMU.

## Codificação da instrução

| Campo | Valor |
|---|---|
| Nome usado neste experimento | `sub.apx` |
| Formato | R-type |
| Opcode | `custom-1` (`0x2B`) |
| `funct3` | `1` |
| `funct7` | `0` |
| Operandos | `rd`, `rs1`, `rs2` |

O identificador interno do decodificador é `subapx`. A instrução é emitida pelo
teste com a diretiva assembler `.insn`, porque o assembler RISC-V não conhece
este opcode customizado. A codificação não colide com o protótipo `addx`, que
usa o mesmo opcode e `funct3 = 0`.

## Semântica aproximada

O tradutor percorre os bits dos operandos e mantém um borrow temporário. Dentro
de cada grupo de quatro bits, usa as equações de um subtrator completo:

```text
propagate       = A XOR B
bit_resultado   = propagate XOR borrow
borrow_seguinte = (NOT A AND B) OR (NOT propagate AND borrow)
```

No começo de cada grupo de quatro bits, o borrow é zerado. Portanto, o borrow
gerado por um nibble não é propagado para o próximo. Cada nibble do resultado é
calculado de forma independente:

```text
resultado_nibble = (nibble_A - nibble_B) módulo 16
```

Isso é a aproximação: a lógica é exata dentro do nibble, mas ignora a dependência
entre nibbles. O resultado depende da representação binária dos operandos e pode
divergir bastante da subtração inteira convencional.

### Exemplos

| Operação | Resultado exato | Resultado de `sub.apx` | Motivo |
|---|---:|---:|---|
| `5 - 10` | `-5` | `11` (`0xB`) | `5 - 10` no nibble baixo resulta em `0xB`; os nibbles superiores são calculados sem borrow |
| `20 - 3` | `17` | `17` (`0x11`) | Não há borrow atravessando uma fronteira de nibble |
| `16 - 1` | `15` (`0x0F`) | `31` (`0x1F`) | O borrow do nibble baixo não chega ao nibble alto |
| `256 - 1` | `255` (`0x0FF`) | `271` (`0x10F`) | O borrow é descartado nas fronteiras dos bits 4 e 8 |
| `200 - 75` | `125` (`0x7D`) | `141` (`0x8D`) | O borrow entre os dois nibbles é ignorado |

## Integração no clone do QEMU

- `target/riscv/insn32.decode`: reserva o padrão R-type para `subapx`.
- `target/riscv/tcg/insn_trans/trans_rvi.c.inc`: implementa a tradução bit a
  bit com operações TCG de extração, XOR, AND, OR e deslocamento; zera o borrow
  a cada quatro bits.
- `tests/tcg/riscv64/test-subapx.c`: emite a instrução com `.insn`, imprime
  operandos e resultados e verifica os casos.
- `tests/tcg/riscv64/meson.build`: registra o teste para o alvo TCG `riscv64`.

O tradutor trata larguras XLEN 32, 64 e 128. **A execução registrada neste
experimento foi somente em XLEN 64**; as outras larguras ainda precisam de
validação funcional.

## Testes

O teste tem três grupos:

1. **Casos dirigidos:** subtração sem borrow, borrow dentro do mesmo bloco,
   borrow descartado nas fronteiras dos bits 4 e 8, blocos independentes e um
   caso com bit alto em XLEN 64.
2. **Exemplos aritméticos em decimal:** imprime o resultado exato e o resultado
   de `sub.apx`, incluindo `5 - 10`.
3. **Teste exaustivo de um nibble:** executa as 256 combinações dos operandos
   `0` a `15` e compara com a subtração módulo 16.

Execute no diretório raiz do clone de trabalho do QEMU:

```bash
build-riscv/run meson test -C build-riscv \
    qemu:riscv64-linux-user-test-subapx --print-errorlogs --verbose
```

Resultado registrado: **1/1 teste passou** em QEMU Linux-user com TCG para
`riscv64`; os casos e seus resultados foram impressos pelo teste. Isso valida
os resultados para os casos cobertos, mas não mede desempenho ou energia de
hardware e não valida XLEN 32 ou 128.
