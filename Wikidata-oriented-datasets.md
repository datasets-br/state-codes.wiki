![](http://yuml.me/fb577a81.png)
```
[linha|classe_semantica]<>--1..*[coluna|tipo;valor;referencia]
[coluna]----1[fonte|principal;secundaria]
```

## As fontes
São três tipos de fonte básicas:
* A **Wikidata**, onde experts editam gerando correções e atualizações, eventualmente novas colunas.
* A **fonte principal**, que determina a chave primária e dados sensíveis. Determinada por exemplo por coleta direta no diário oficial e/ou planilhas oficiais.
* **Fontes secundárias** não utilizada na wikidata mas referentes ao mesmo dado obtido na Wikidata. Se prestam a fazer verificação cruzada.
* **Fontes-extra**, de dados não-usados na Wikidata mas necessários ao dataset. Podem ser dados calculados.

## O processo

Os tipos de atualização são determinados pelos tipos de fonte: atualização da fonte principal, tal como IBGE, que requer ser "puxada" para cá; atualização das fontes secundárias supostamente já abastecidas na Wikidata, portanto requer "puxar a Wikidata para cá"... e fontes-extra ou fontes secundárias, também puxadas para cá, e para fazer verificação cruzada.

1. Trazer ou atualizar a fonte principal atualizada
2. Atualizar dump Wikidata
3. Auditar 
4. Trazer demais fontes e auditar
5. Gerar sugestões de correção da Wikidata se necessário.

