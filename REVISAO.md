# Revisão do teste do motor de carteira

Arquivo para o GPT anotar o que encontrar ao revisar o `index.html`. O Claude lê este arquivo quando o Henan pedir.

Site: https://pcpeth.github.io/teste-motor-carteira/

## Como anotar

Uma entrada por achado, no fim do arquivo, neste formato:

```
### N. Título curto
- Onde: trecho, função ou teste (ex.: `rodar`, teste "Entrega parcial")
- Gravidade: erro / dúvida / sugestão
- O que acontece: descrição objetiva
- Como reproduzir: base, opções marcadas e resultado esperado x obtido
- Sugestão: opcional
```

Não apague entradas antigas. Marque o status no fim da entrada: `Status: corrigido (commit 868c542, 19 de 19 testes passando)`, `Status: corrigido` ou `Status: descartado`.

## Achados

### 1. O teste de empate compara só a quantidade liberada
- Onde: teste "Sem nada pronto, os dois cálculos empatam"
- Gravidade: sugestão
- O que acontece: o teste compara apenas as strings `id:lib` dos pedidos. Mesmo que os métodos produzam faltas diferentes ou consumam materiais diferentes, ele ainda passa se liberarem a mesma quantidade por pedido; portanto, o título sugere equivalência mais ampla do que a asserção verifica.
- Como reproduzir: com a base original, deixe em zero os estoques de todos os itens que têm filhos e mantenha só estoque como fonte. O teste passa quando a quantidade liberada coincide, sem conferir `faltas`, saldos restantes ou árvores.
- Sugestão: restringir o nome/descrição do teste à igualdade de unidades liberadas, ou comparar também faltas e consumo dos dois métodos.
Status: corrigido (commit 868c542, 19 de 19 testes passando)

### 2. Pedido com quantidade zero é contado como completo
- Onde: `montaveis`, `rodar` e campo de quantidade da carteira
- Gravidade: dúvida
- O que acontece: a interface permite quantidade zero (atributo `min="0"` e `num` retorna zero). Para esse pedido, `montaveis` libera 0 e `rodar` define `pend=0`; assim `livre` é verdadeiro e a tela conta um pedido completo, apesar de não haver unidades para atender.
- Como reproduzir: altere a quantidade de um pedido para 0. Resultado atual: ele aparece como completo e aumenta a contagem de pedidos completos; esperado depende da regra de negócio, mas normalmente um pedido zerado deveria ser rejeitado ou excluído das métricas.
- Sugestão: definir explicitamente a regra para pedidos zerados e testar a contagem/reserva nesse caso.
Status: corrigido (commit 868c542, 19 de 19 testes passando)

### 3. Datas impossíveis persistidas passam pela validação superficial
- Onde: `dataOk` e `aplicar`
- Gravidade: dúvida
- O que acontece: `dataOk` verifica somente o formato `AAAA-MM-DD`, não se a data existe no calendário. `aplicar` aceita datas do estado salvo que passam nessa expressão, mesmo que sejam impossíveis; depois o motor as ordena e compara como texto, enquanto um campo `type="date"` não consegue representá-las corretamente.
- Como reproduzir: no estado `motor-carteira-1` do localStorage, grave em um pedido ou ordem uma data como `2027-02-31` (preservando os demais campos). Recarregue. A data é aceita pelo estado e pode influenciar a ordenação ou a elegibilidade de compras como se fosse válida.
- Sugestão: validar que a data parseada retorna exatamente os mesmos componentes de ano, mês e dia antes de aplicar estado persistido.
Status: corrigido (commit 868c542, 19 de 19 testes passando)

### 4. Folha produzida ou beneficiada também limita a montagem
- Onde: `explodir` e `atender`; seção "O que este teste ainda não faz"
- Gravidade: dúvida
- O que acontece: `explodir` registra falta sempre que um item sem filhos não tem saldo, sem consultar `db.itens[item][1]`. Assim, uma folha classificada como produzido (`P`) ou beneficiado (`B`) limita `montaveis` do mesmo modo que uma matéria-prima comprada (`C`), embora a seção de limitações diga que somente item comprado em falta limita as unidades.
- Como reproduzir: em uma base de teste, deixe sem filhos um item tipo `P` (por exemplo, remova as linhas de estrutura de `SB-30`), deixe seu estoque em zero e peça uma unidade dele. Nível por nível retorna zero liberadas e falta de `SB-30`. Pela regra descrita, a falta de item não comprado deveria ser tratada como algo a produzir e não limitar unidades, ou a limitação precisa ser explicitada.
- Sugestão: decidir e documentar a regra para item produzido/beneficiado sem estrutura; se não deve limitar, usar o tipo do item ao decidir quais faltas entram no cálculo de capacidade.
Status: corrigido (commit f11beca, 20 de 20 testes passando)
