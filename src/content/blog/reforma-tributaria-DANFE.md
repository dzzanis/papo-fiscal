---
author: Papo Fiscal
pubDatetime: 2026-12-20T10:31:00Z
title: "Reforma Tributária: novo DANFE em produção em 1º de dezembro de 2026"
slug: reforma-tributaria-novo-danfe
featured: false
draft: false
tags:
  - Reforma Tributária
  - DANFE
  - Nota Técnica
  - DF-e
  - NF-e
description: "Veja o que muda no novo DANFE da NF-e com a Reforma Tributária: cClassTrib, IBS, CBS, IS, totais e QR Code."
---

A Reforma Tributária do Consumo traz mudanças importantes para a apresentação das informações fiscais nos documentos eletrônicos. Com a **Nota Técnica 2026.010**, o DANFE da NF-e (modelo 55) ganha um novo leiaute para apresentar os valores e as informações relacionados ao IBS, à CBS e ao Imposto Seletivo (IS).

As alterações afetam principalmente a identificação do emitente, a discriminação dos tributos por item e os totais da operação. A implantação em produção está prevista para **1º de dezembro de 2026**. Já a representação do preço comercial final no valor dos produtos e total do documento, já considerando IBS, CBS e IS quando incidentes, deverá ser aplicado quando estes tributos passarem a ser efetivamente praticados na operação e cobrados do adquirente partir de 2027.

A seguir, veja o que muda no documento auxiliar.

## Sumário

# 1. Identificação do emitente e regime tributário

No quadro de identificação do emitente, o novo DANFE passa a apresentar o **Código do Regime Tributário (CRT)**.

A NT também reserva uma área para o **Tipo de Regime de Apuração do IBS e da CBS**. Entretanto, a identificação desse tipo depende de especificação técnica complementar, que deverá definir o campo correspondente no XML e sua apresentação.

Portanto, essa área reservada não deve ser confundida com uma informação já obrigatória para impressão no leiaute atual.

<!-- Exemplo ilustrativo do quadro de identificação do emitente -->
<div class="my-6 overflow-hidden border border-black bg-white text-black dark:!text-black dark:[&_strong]:!text-black">
  <div class="border-b border-black p-3 text-center">
    <div class="text-xs font-bold">IDENTIFICAÇÃO DO EMITENTE</div>
    <div class="mt-2 text-base font-bold">EMPRESA EXEMPLO LTDA.</div>
    <div class="text-xs">Rua Exemplo, 100 — Cidade/UF — CEP 00000-000</div>
    <div class="text-xs">CNPJ: 00.000.000/0001-00</div>
  </div>
  <div class="grid grid-cols-1 sm:grid-cols-2">
    <div class="border-b border-black p-2 text-xs sm:border-b-0 sm:border-r">
      <strong>Código do Regime Tributário (CRT)</strong>
      <div class="mt-1">3 — Regime Normal</div>
    </div>
    <div class="p-2 text-xs">
      <strong>Tipo de Regime de Apuração do IBS e da CBS</strong>
      <div class="mt-1 text-gray-600">Área reservada conforme especificação futura.</div>
    </div>
  </div>
</div>

# 2. Produtos e serviços: informações tributárias por item

Esta é uma das principais mudanças do DANFE. O quadro de produtos e serviços passa a apresentar, além das informações tradicionais, os dados de IBS, CBS e IS individualmente por item.

Entre as novas informações estão:

- **`cClassTrib`**: código de classificação tributária do IBS e da CBS. Complementa o CST e identifica o enquadramento tributário aplicável à operação de cada item. Como a classificação pode variar, o código deve ser apresentado individualmente.
- **Bases de cálculo**: valores utilizados para o cálculo dos tributos.
- **Alíquotas**: percentuais aplicáveis ao IBS estadual, IBS municipal, CBS e, quando cabível, IS.
- **Valores dos tributos**: valores calculados para cada tributo.

Um detalhe importante é a regra para apresentação das alíquotas: quando houver redução de alíquota ou nas hipóteses de compra governamental previstas na especificação, deve ser impressa a **alíquota efetiva (`pAliqEfet`)**. Nas demais situações, são apresentadas as alíquotas correspondentes ao IBS e à CBS.

## Exemplo de apresentação dos itens

O `cClassTrib` aparece junto à descrição do produto, sem necessidade de criar uma nova coluna. A tabela mantém as oito colunas, organizando as informações tributárias em linhas dentro dos campos de bases de cálculo, alíquotas e valores.

<div class="my-6 overflow-x-auto bg-white text-black">
  <table class="w-full min-w-max border-collapse text-[10px] dark:!text-black dark:[&_th]:!text-black dark:[&_strong]:!text-black leading-tight">
    <thead>
      <tr class="bg-gray-100 text-center font-bold">
        <th class="border border-black p-2">DESCRIÇÃO DO PRODUTO / SERVIÇO</th>
        <th class="border border-black p-2">CST / CFOP</th>
        <th class="border border-black p-2">QTD / UN</th>
        <th class="border border-black p-2">VLR UNIT</th>
        <th class="border border-black p-2">VLR TOTAL</th>
        <th class="border border-black p-2">BASES DE CÁLCULO</th>
        <th class="border border-black p-2">ALÍQUOTAS</th>
        <th class="border border-black p-2">VALOR DOS TRIBUTOS</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="border border-black p-2 align-top">
          <strong>PRODUTO EXEMPLO</strong><br>
          Código: 0001<br>
          NCM: 00000000<br>
          <strong>cClassTrib:</strong> 000000<br>
          [Informações adicionais do item]
        </td>
        <td class="border border-black p-2 text-center align-top">000 / 0000</td>
        <td class="border border-black p-2 text-right align-top">000.000.000,000 [UN]</td>
        <td class="border border-black p-2 text-right align-top">100,00</td>
        <td class="border border-black p-2 text-right align-top">200,00</td>
        <td class="border border-black p-2 align-top">
          <div class="space-y-1">
            <div class="flex justify-between gap-2"><span>ICMS</span><span>200,00</span></div>
            <div class="flex justify-between gap-2"><span>IBS/CBS</span><span>200,00</span></div>
            <div class="flex justify-between gap-2"><span>IS</span><span>—</span></div>
            <div class="flex justify-between gap-2"><span>IPI</span><span>—</span></div>
          </div>
        </td>
        <td class="border border-black p-2 align-top">
          <div class="space-y-1">
            <div class="grid grid-cols-2 gap-2">
              <div class="flex justify-between gap-1"><span>ICMS</span><span>—</span></div>
              <div class="flex justify-between gap-1"><span>CBS</span><span>—</span></div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div class="flex justify-between gap-1"><span>IBS UF</span><span>—</span></div>
              <div class="flex justify-between gap-1"><span>IPI</span><span>—</span></div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div class="flex justify-between gap-1"><span>IBS Mun.</span><span>—</span></div>
              <div class="flex justify-between gap-1"><span>IS</span><span>—</span></div>
            </div>
          </div>
        </td>
        <td class="border border-black p-2 align-top">
          <div class="space-y-1">
            <div class="grid grid-cols-2 gap-2">
              <div class="flex justify-between gap-1"><span>ICMS</span><span>—</span></div>
              <div class="flex justify-between gap-1"><span>CBS</span><span>—</span></div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div class="flex justify-between gap-1"><span>IBS UF</span><span>—</span></div>
              <div class="flex justify-between gap-1"><span>IPI</span><span>—</span></div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div class="flex justify-between gap-1"><span>IBS Mun.</span><span>—</span></div>
              <div class="flex justify-between gap-1"><span>IS</span><span>—</span></div>
            </div>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<p class="my-2 text-center text-xs italic">Exemplo ilustrativo.</p>

A inclusão do `cClassTrib` merece atenção nos sistemas emissores: a classificação tributária precisa estar coerente com o CST e com as características da operação, além de ser apresentada corretamente no DANFE.

# 3. Produtos e serviços: evidenciar o preço comercial com IBS/CBS/IS

Esse ponto foi acrescido pela versão 1.10 da nota técnica, publicada em 07/12/26, e sua implantação em produção deverá ser realizada em 2027. A alteração estabelece uma regra transitória para que os valores comerciais impressos no DANFE possam divergir dos valores fiscais existentes no XML, enquanto novos campos para o preço comercial final não sejam criados.

Regras para impressão do valor comercial final no quadro “Dados dos Produtos/Serviços”:

- `VLR UNIT` deve representar o preço comercial final anunciado ou pactuado, já considerando IBS, CBS e IS quando incidentes;
- `VLR TOTAL` do item deve corresponder à quantidade comercializada multiplicada pelo preço unitário comercial, antes dos descontos e acréscimos (frete e despesas acessórias) destacados no item;

O campo “VALOR TOTAL DOS PRODUTOS” deverá corresponder à soma dos valores totais comerciais dos itens apresentados no DANFE, antes dos acréscimos e descontos destacados. Os campos de frete, seguro, outras despesas e desconto deverão representar os respectivos somatórios comerciais.

O campo “VALOR TOTAL DA NOTA” deverá representar o preço final efetivamente cobrado do adquirente, já considerados todos os componentes e os novos tributos incidentes, sem duplicidade. Qquando informado, o ´vNFTot´ deve ser conciliado com o valor total comercial impresso.

> Os valores fiscais do XML, como vNF, vProd, vFrete, vDesc e vOutro, não devem ser alterados.

Consta que o frete, seguro, desconto e outras despesas também podem divergir dos respectivos campos fiscais do XML, "_considerando os efeitos do IBS, da CBS e do IS, quando incidentes_". Mas esse ponto fica bem ambiguo, a princípio não gera uma alteração prática, pois esses acréscimos e deduções já são tratados separadamente. O trecho do texto que fala para considerar os efeitos do IBS/CBS/IS sobre esses valores, não descreve nenhuma regra de cálculo para, por exemplo, considerar a parcela do IBS/CBS/IS sobre estes componentes. Logo, entende-se que o IBS/CBS/IS total do item deva estar somado no valor total do item.

# 4. Totais da NF-e

O quadro de totais também é ampliado para contemplar os novos tributos.

A NT prevê um novo bloco denominado **Total do IBS/CBS/IS**, posicionado após o bloco de totalização do ICMS/IPI. Nele, podem ser apresentados os valores consolidados de:

- IBS estadual;
- IBS municipal;
- CBS;
- Imposto Seletivo;
- IBS e CBS monofásicos;
- IBS e CBS monofásicos por retenção.

Assim, o documento passa a permitir a visualização dos valores totais dos novos tributos, sem depender da conferência individual de todos os itens.

## Exemplo de apresentação dos totais

<div class="my-6 grid grid-cols-1 gap-3 border border-black bg-white p-3 text-black dark:!text-black dark:[&_strong]:!text-black sm:grid-cols-2">
  <div class="border border-black">
    <div class="border-b border-black bg-gray-100 p-2 text-center text-xs font-bold">TOTAL DO ICMS/IPI</div>
    <div class="space-y-2 p-3 text-xs">
      <div class="flex justify-between gap-3"><span>Base de cálculo do ICMS</span><strong>200,00</strong></div>
      <div class="flex justify-between gap-3"><span>Valor do ICMS</span><strong>—</strong></div>
      <div class="flex justify-between gap-3"><span>Valor do IPI</span><strong>—</strong></div>
    </div>
  </div>
  <div class="border border-black">
    <div class="border-b border-black bg-gray-100 p-2 text-center text-xs font-bold">TOTAL DO IBS/CBS/IS</div>
    <div class="space-y-2 p-3 text-xs">
      <div class="flex justify-between gap-3"><span>Valor do IBS UF</span><strong>—</strong></div>
      <div class="flex justify-between gap-3"><span>Valor do IBS Município</span><strong>—</strong></div>
      <div class="flex justify-between gap-3"><span>Valor da CBS</span><strong>—</strong></div>
      <div class="flex justify-between gap-3"><span>Valor do IS</span><strong>—</strong></div>
      <div class="flex justify-between gap-3"><span>IBS/CBS monofásicos e retidos</span><strong>—</strong></div>
    </div>
  </div>
</div>

<p class="mb-4 text-center text-xs italic">Exemplo ilustrativo de organização visual dos totais.</p>

# 5. QR Code no novo DANFE

A NT 2026.010 também trata do uso do **QR Code no DANFE modelo 55**.

O grupo ZX do XML já contempla os campos `qrCode` e `urlChave`, utilizados nas hipóteses previstas pela documentação técnica. A Nota Técnica anuncia que será publicada uma alteração específica para regulamentar expressamente sua utilização também nos leiautes de impressão **retrato e paisagem**.

Essa especificação complementar deverá estabelecer as condições de preenchimento dos campos, as regras de formação e validação do QR Code e o acesso à consulta pública da NF-e.

Portanto, a NT 2026.010 antecipa essa ampliação, mas as regras específicas ainda dependem da publicação técnica complementar.

# 6. O que muda na prática para os sistemas emissores?

As mudanças exigem atenção principalmente em três pontos:

1. **Geração do XML:** garantir o preenchimento correto dos grupos e campos de IBS, CBS e IS, conforme as regras aplicáveis à operação.
2. **Impressão do DANFE:** adaptar o leiaute para apresentar as informações tributárias por item e nos totais, respeitando os modelos de referência em retrato e paisagem.
3. **Manutenção do leiaute:** acompanhar novas versões das Notas Técnicas, pois campos, regras de validação e orientações de impressão podem ser atualizados.

É importante destacar que a NT 2026.010 trata da **representação das informações no DANFE**, utilizando os dados definidos na documentação técnica do XML da NF-e. Portanto, a adaptação da impressão deve acompanhar a correta implementação dos campos e regras de tributação.

# 7. Conclusão

O novo DANFE passa a refletir a composição tributária da Reforma Tributária do Consumo, incorporando informações de IBS, CBS e Imposto Seletivo na identificação dos itens e nos totais da NF-e.

Para os fornecedores de sistemas emissores, o desafio não está somente em incluir novos campos na impressão, mas em garantir que as informações do XML, a classificação tributária dos itens e os valores calculados estejam consistentes com as regras vigentes.

> **A implantação em produção está prevista para 1º de dezembro de 2026.** Acompanhar as atualizações das Notas Técnicas será essencial para garantir a adequação dos sistemas e dos documentos fiscais.

Gostou deste conteúdo? Compartilhe com seus colegas e amigos que também podem se beneficiar destas informações.

Até a próxima! 👋

---

Precisando de apoio jurídico?

Entre já em contato com o nosso parceiro o advogado Rodrigo Zanis!

Serviços personalizados e de excelência na área da advocacia, de forma inovadora, eficaz e ágil.

<div class="text-center gap-0 shadow-[0.1rem_0.2rem_0.2rem_0.2rem_lightgray] rounded-2xl box-border transition ease-in-out delay-150 hover:scale-105 hover:-translate-y-1 p-3">
  <a href="https://rodrigozanis.adv.br" target="_blank" class="no-underline">
    <div>
      <img src="/assets/logo-rz-consultoria-e-assessoria-juridica.png" class="h-48 w-48 mx-auto" alt="logo advogado Rodrigo Zanis">
      <p class="text-xl font-medium text-black">Advogado Rodrigo Zanis</p>
      <strong class="text-slate-500">Consultoria e Assesoria Jurídica</strong>
    </div>
  </a>
</div>

---
