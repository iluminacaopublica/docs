# Changelog

Formulário de Relatório de Vistoria de Fiscalização (antes: Relatório de Vistoria com Parecer de Fiscalização; antes: Termo de Aceite de Obra de Expansão) · SMOB/DIIP · Contrato nº 208/2025.

## 2.5 – 17/12/2026

### Adicionado
- O histórico de PDFs agora traz, fixos na página, os 14 Relatórios de Vistoria de Fiscalização já emitidos no SID (nº 4 a 12 e 14 a 18, conferidos em 17/12/2026), marcados com "SID". Aparecem iguais em qualquer navegador. Os gerados no próprio navegador entram junto, com botão para remover.
- O próximo número sugerido e o aviso de número repetido consideram também os emitidos no SID.

### Atenção
- A lista do SID é parte do código (`HIST_SID`) e precisa ser atualizada a cada nova emissão.

## 2.4 – 17/12/2026

### Adicionado
- Caixa do histórico de PDFs com status visível ("N relatórios guardados neste navegador"), que fica vermelha com aviso quando o navegador não consegue gravar (aba anônima ou armazenamento bloqueado). O aviso também aparece ao gerar o PDF.
- Botões Exportar e Importar no histórico: baixam e juntam um arquivo .json, sem duplicar registros e ordenando por data, para levar o histórico a outro navegador ou recuperá-lo depois de uma limpeza.
- A página pede ao navegador armazenamento persistente.

## 2.3 – 17/12/2026

### Adicionado
- 11 obras no menu "Obras com orçamento aprovado" (de 19 para 30), todas no grupo "Autorizadas": Avenida General Meira (ciclofaixa, 91 pontos), Batalhão da Polícia Militar (48), Alameda Ametista (CMEI Ouro Verde, 1), Avenida Gramado (1), Rua Sérgio Gaspareto (5), Avenida Felipe Wandscheer (7), Estacionamento do Hospital Municipal (21), CMEI Viviane Jara Benites (32), Rua Airton Moreira (3), Avenida Olímpio Rafagnin (21) e Rua Perdigão.
- Quantidades e valores unitários conforme as planilhas "Custo de Expansão" (valor ajustado).

### Atenção
- Avenida General Meira: quantidades, valores e descrição dos serviços conferidos na Carta PROJ 003/2026 da IP FOZ (40 pontos da Cota Expansão 2 a R$ 5.174,19 e 51 da Cota Expansão 6 a R$ 2.874,41; total R$ 353.562,51).
- Rua Perdigão: Ofício 16473/2026 (R$ 13.949,97); quantidade, cota e valor unitário ficam para preencher.
- Cotas 6 e 7: a descrição usa o texto genérico do serviço; conferir com o Anexo 7.

## 2.2 – 05/11/2026

### Alterado
- Documento renomeado para **Relatório de Vistoria de Fiscalização**.
- A data do relatório vem preenchida com o dia de hoje (editável).
- Campos em branco de assinatura não imprimem mais o rótulo (sem "Matrícula ________").

### Adicionado
- Histórico de PDFs gerados, à esquerda, com número e obra; aviso ao repetir um número já usado.
- "Ciente (s):" antes das assinaturas da IP FOZ, com Daniella de Oliveira e Alan Pereira Silva selecionáveis (campo CPF).

## 2.1 – 03/11/2026

### Removido
- Campos opcionais da versão 2.0 (ofício de aprovação do projeto, carta da concessionária, ART, data de conclusão, data de energização e placa de obra): dificultavam o preenchimento rotineiro.

## 2.0 – 01/11/2026

### Alterado
- O documento deixa de ser "Termo de Aceite de Obra de Expansão" e passa a ser **Relatório de Vistoria com Parecer de Fiscalização**. O Termo de Aceite é ato do Verificador Independente (Caderno de Encargos, item 16.1.12); a Prefeitura registra a vistoria e emite parecer, sem aceitar a obra.
- Decisão (aceitar / aceitar com ressalvas / não aceitar) substituída por parecer: conforme o projeto aprovado, com pendências ou em desconformidade.
- Disposições finais reescritas: o relatório não substitui o Termo de Aceite da OPUS, não exclui a responsabilidade da concessionária e é encaminhado por ofício à concessionária, com cópia ao Verificador Independente.
- "Vistoria de recebimento" passa a "Vistoria em campo"; arquivo gerado agora se chama `Relatorio_de_Vistoria_...pdf`.

### Adicionado
- Campos opcionais na identificação da obra, que só aparecem no PDF quando preenchidos: ofício de aprovação do projeto, carta da concessionária, ART de execução (CREA-PR), comunicação de conclusão da obra (Anexo 4, item 7.2.4), data da energização e placa de obra no padrão do Município.

### Removido
- Condicionamento da liberação de valores ao saneamento das pendências e a frase de que a obra aceita passa a integrar a rede municipal.

## 1.3 – 30/10/2026

### Adicionado
- Aviso em vermelho ao escolher uma obra com pontos a conferir. O aviso aparece só no formulário, não entra no PDF:
  - Bosque Guarani: 206 pontos no ofício, 234 no painel.
  - Playground Winkert: 1 ponto no ofício (1 poste com 3 luminárias), 3 no painel.
  - Fiorino Brol: 208 pontos no ofício, 209 no painel.
  - João Paulo II: verificar se os 44 pontos são adicionais (Cota Expansão) ou modernização.
  - Campo CRG14 e Campo/Três Bandeiras: os ofícios 7456 e 9201 só pediram estudo de viabilidade, sem aprovação de orçamento.

### Alterado
- Valor unitário da Av. Fiorino Brol preenchido: R$ 5.174,11, conforme a Carta 020/2026.

## 1.2 – 30/10/2026

### Adicionado
- Menu "Obras com orçamento aprovado", ao lado de "Carregar exemplo", com as 19 obras autorizadas (energizadas, em execução e autorizadas).
- Ao escolher uma obra, o termo é pré-preenchido com logradouro, bairro, serviços (cota, quantidade autorizada e valor unitário) e, quando conhecido, o responsável técnico. O que não consta nos ofícios fica em branco.
- Número, ano e data do termo são mantidos ao trocar de obra. Quantidades executadas, vistoria, pendências e decisão ficam para o fiscal.
- Dados dos ofícios SMOB/DIIP cruzados com o painel obras.ipfoz.com.br; onde há divergência, vale o ofício.

## 1.1 – 29/10/2026

### Alterado
- Identificação da obra no PDF reduzida a três linhas: obra/logradouro, bairro e responsável técnico do projeto executivo.
- Vistoria de recebimento reduzida de 14 para 9 itens; a numeração é refeita automaticamente.

### Adicionado
- Caixa de seleção para o Eng. Higor dos Santos Alves (CREA BA-3000150337/D) no campo de responsável técnico. Marcar preenche o campo; desmarcar limpa.

### Removido
- Campos de identificação: tipo de ponto/Cota Expansão, ofício de solicitação, carta da concessionária e data, ofício de aceite do orçamento e data, folha/data do projeto e data da vistoria.
- Itens da vistoria: iluminância e uniformidade (ABNT NBR 5101), pontos acendendo e apagando, pontos cadastrados e georreferenciados, local limpo e recomposto, segurança da execução e sinalização de obra.

## 1.0 – 28/10/2026

- Versão inicial: formulário em página única que preenche o termo e gera o PDF com o timbrado da Prefeitura, direto no navegador.
