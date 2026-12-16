---
name: "skilldoc"
description: "Cria o estudo de BI no padrão completo: apresentação HTML, Excel com aba Dashboard e checagens, documentação (Claude Doc e Word) e script de validação em Python."
---

# skillDoc · Documentação de estudo de BI (padrão completo)

Use quando Valter pedir a documentação de um estudo ("crie o doc do estudo", "documentação como no outro estudo", "novos estudos DOC"). Se o estudo já está pronto, o doc descreve o que foi entregue e não refaz a análise. Se só vieram as bases e a pergunta, primeiro monte os entregáveis do estudo (seções abaixo) e depois documente.

Todo estudo sai com **cinco entregáveis**, sempre:

1. **Apresentação HTML** (`<Cliente>_<Estudo>.html`): dashboard gerencial em telas, para reunião.
2. **Excel** (`<Cliente>_<Estudo>.xlsx`) com a aba Dashboard, as abas de resultado, a base tratada, Regras_Descartes e Checagens.
3. **Documentação**: Claude Doc e versão Word (`Documentacao_Estudo_<Nome>.docx`).
4. **Script de validação em Python** (`validar_<estudo>.py` + `validar_<estudo>.bat`).
5. **Apresentação mobile** (`<Cliente>_<Estudo>_mobile.html`): versão da apresentação para celular.

Os cinco usam os mesmos números, calculados uma vez na preparação. Toda mudança de regra é aplicada nos cinco.

## Antes de escrever

Junte do próprio estudo (scripts, Excel, HTML, JSON de dados, conversa):
- objetivo, cliente interno ou externo, escopo (lojas, redes, período) e entregáveis;
- resultado principal e 4 a 6 resultados de apoio, cada número com origem (dado real / estimativa / base ilustrativa) e período;
- lista de KPIs com regra de cálculo e onde aparecem (tela do HTML, aba do Excel);
- telas da apresentação (título, o que mostra, interação) e abas do Excel;
- bases usadas (arquivo, aba, colunas, linhas), regras de tratamento em ordem, contagem de lojas por etapa e descartes com quantidade e motivo;
- resultado das checagens do Excel e do script de validação, e os pontos de atenção de dado.

Nunca invente número: o que faltar vira uma linha de pergunta em aberto.

## Excel do estudo com Dashboard gerencial (sempre)

Arquivo `<Cliente>_<Estudo>.xlsx` (ou `Black_<Estudo>.xlsx`), fonte Arial, montado com openpyxl e recalculado com o `recalc.py` da skill xlsx (zero erros). Abas, nesta ordem:

1. **Dashboard** (primeira aba, sem linhas de grade, largura A:N):
   - faixa de título (fundo 333F48, letra branca 18) e linha de fonte em itálico: origem dos dados (dado real) e período;
   - 4 a 6 cartões de KPI: rótulo em faixa (azul 0E11A8 nos principais, 333F48 nos de apoio) e número grande (22, negrito) ligado por fórmula à aba Resumo;
   - uma frase de leitura em azul com o resultado principal e o número (texto fixo, sem TEXT(): o formato muda com o idioma do Excel);
   - 2 gráficos de barras (openpyxl BarChart, cor 1FA800, rótulo de dados, eixo começando em 0, sem legenda): a quebra pedida (dia, tipo) e as 12 maiores do recorte principal (bandeira, rede), barras horizontais ordenadas da maior para a menor;
   - abaixo dos gráficos (a partir da linha 32): tabela das 12 maiores com total, ligada por fórmula às abas de detalhe; à direita, "Pontos de atenção" em tópicos e o placar `=Checagens!<célula Resultado>` em verde;
   - decisão pendente (quando houver): quadro em vermelho com as duas contagens lado a lado e a diferença; valor calculado fora da planilha leva nota dizendo que é fixo.
2. **Resumo**: indicadores com Valor (fórmula sobre a base) e Regra.
3. **Uma aba por quebra pedida** (Por_Bandeira, Por_Tipo, por dia…): SUMIFS/COUNTIFS sobre a base, linha Total e %.
4. **Base tratada** (Base_<Nome>): uma linha por registro, com colunas auxiliares de contagem (1 = conta loja, 1 = conta na regra) e coluna Alerta.
5. **Regras_Descartes**: base, chave, regras, descartes com quantidade e motivo, pontos de atenção.
6. **Checagens** (base origem x relatório): colunas `# | Checagem | Base origem | De onde vem (base origem) | Relatório | Onde aparece (relatório) | Diferença | Status`.
   - **Base origem** = número contado direto do arquivo recebido (linhas brutas − descartes, soma bruta) ou da base tratada linha a linha; "De onde vem" cita o arquivo ou a aba e a regra.
   - **Relatório** = número que aparece no Dashboard e nas abas de resultado; "Onde aparece" cita a aba, o cartão ou o gráfico.
   - Uma checagem por KPI do Dashboard e por quebra (total, por bandeira, por tipo, por dia, lojas, período). Diferença = Relatório − Base origem; Status OK/ALERTA; linha Resultado "N de N checagens OK", ligada ao Dashboard.
   - Nota no topo explicando o que é base origem e o que é relatório.

Antes de entregar: converter só a aba Dashboard para PDF (LibreOffice, paisagem, 1 página) e olhar se nada se sobrepõe.

## Apresentação HTML (sempre)

Um arquivo HTML autocontido, no padrão visual dos estudos anteriores: fundo escuro, verde 30EA03 / 1FA800 para destaque, cinza 8D979D, fontes Newsreader (títulos) e IBM Plex Sans/Mono, marca do cliente no topo e linha de cabeçalho com estudo e período. Navegação por setas e rodapé com nome da tela e número.

Telas, nesta ordem:
1. **Capa**: título curto, frase com o resultado principal e o número, gráfico pequeno (barras por dia, tipo ou rede) e 4 cartões de KPI.
2. **Uma tela por quebra pedida** (bandeira, tipo, dia, rede, UF…): título = conclusão com o número em destaque; gráfico de barras das 12 maiores com rótulo; tabela completa com total em tela própria (rolagem dentro do cartão).
3. **Loja a loja**: tabela com filtro por bandeira/rede, busca por nome, ordenação no cabeçalho e linha de total que soma só o filtrado.
4. **Decisão pendente** (quando houver): as duas contagens lado a lado, exemplo real e tabela das maiores diferenças.
5. **Regras e qualidade**: base, descartes, chave, pontos de atenção e placar das checagens.

Regras do HTML: nota de fonte em toda tela (origem do dado, período, regra); botões e campos não roubam as teclas de navegação (stopPropagation em pointerdown/mousedown, blur após clique); nenhum texto sobre outro. Antes de entregar, abrir com Playwright (Chrome) em 1600×900 e em 1060×600, capturar todas as telas, conferir que não há erro no console e olhar cada captura.

## Apresentação mobile (sempre)

Arquivo HTML autocontido `<Cliente>_<Estudo>_mobile.html`, com os mesmos números, telas e padrão visual da apresentação HTML, adaptado para celular em retrato:
- layout de uma coluna, rolagem vertical (uma tela abaixo da outra) ou troca de tela por deslize/toque, sem depender de teclado;
- cartões de KPI empilhados (2 por linha no máximo), texto mínimo 14px, alvos de toque com 44px ou mais;
- gráficos com barras horizontais e rótulos legíveis na largura do celular; tabelas largas com rolagem lateral dentro do cartão e primeira coluna fixa;
- filtros e busca da tela Loja a loja mantidos, em campos de largura total;
- nota de fonte em toda tela, como na versão desktop.

Antes de entregar, abrir com Playwright em 390×844 e 360×740, capturar todas as telas, conferir que não há erro no console nem rolagem horizontal da página e olhar cada captura. O script de validação também confere os KPIs do HTML mobile.

## Script de validação em Python (sempre)

`validar_<estudo>.py`, independente do código que montou o estudo:
- lê as bases brutas recebidas e refaz os KPIs do zero com as mesmas regras (descartes, chave, regra de contagem);
- abre o Excel (`openpyxl`, `data_only=True`), o HTML e o HTML mobile e compara cada KPI e cada quebra com o valor recalculado;
- acha os arquivos sozinho pelo conteúdo ou pelo nome (aba, colunas), com `--pasta` e `--<arquivo>` opcionais, e pasta padrão = a pasta de entregáveis do estudo;
- imprime uma linha por checagem (`ITEM | ESPERADO | NO ARQUIVO | OK/FALHA/ALERTA`) e o placar final; código de saída 1 se houver falha;
- `ALERTA` só para qualidade de cadastro que não muda o resultado.

Junto vai `validar_<estudo>.bat` (instala pandas, openpyxl e python-calamine se faltar e roda o script na pasta). Rodar o script antes de entregar e registrar o placar na seção 4 do doc, com o comando exato para Valter rodar na máquina dele.

## Estrutura do doc (sempre nesta ordem)

1. Título: `Documentação · <nome do estudo>`; linha de autoria com data e autor.
2. **Índice** automático (bloco ```toc).
3. **Objetivo e resultado** (ou Objetivo e escopo): primeira frase = resultado principal com número e origem; tabela Item | Definição (cliente, lojas, redes, período/antes/depois, entregáveis); lista de resultados principais; ressalva de causalidade quando houver.
4. **1. KPIs e cálculos utilizados**: tabela KPI | Definição | Regra de cálculo | Onde aparece; fórmula principal em texto ou bloco latex.
5. **2. Visuais**: resultado das quebras pedidas em tabela (12 maiores + "Demais" + Total); 2.x Apresentação HTML (tabela Tela | Título | O que mostra | Interação); 2.x Apresentação mobile (o que muda em relação à desktop e como navegar no celular); 2.x Excel (tabela Aba | Conteúdo, começando pela aba Dashboard).
6. **3. Origem dos dados**: tabela Base | Arquivo · aba | Colunas usadas | Linhas; 3.1 Regras de tratamento (lista numerada); 3.2 Lojas do estudo (funil em tabela Etapa | Lojas); 3.3 Registros descartados (tabela com total).
7. **4. Validação e qualidade de dados**: frase com o placar das checagens do Excel e do script de validação; comando exato para rodar o script (pasta e arquivo); 4.1 Pontos de atenção (Ponto | Lojas | Efeito no estudo | Ação).
8. **Controle de aprovação**: tabela de 6 colunas; linha 1 = `Criado por Valter Faustino` | `Revisado por` | `Aprovado por`, cada uma mesclada sobre 2 colunas; linha 2 = Nome | Assinatura (×3, negrito); mais 5 linhas vazias.

Regras de escrita: português do Brasil, frases curtas, sem adjetivo; toda cifra com origem; nomes das telas e abas iguais aos entregáveis; lições do case de referência (comparar par a par, descartes visíveis com motivo, total coerente com as partes).

## Como construir o Claude Doc

1. Primeira chamada: criar o doc com título, linha de autoria e um bloco pendente por seção acima.
2. Abrir o doc para o usuário e preencher uma seção por chamada, na ordem.
3. Tabela de aprovação: escrever em markdown e depois mesclar o cabeçalho, uma chamada por mesclagem: `set` `colspan: 2` na célula 1, 3 e 5 da primeira linha e `delete` da célula vazia ao lado (com `ifRev` da leitura).
4. Fechar com uma linha curta e o link do doc.

## Versão Word (salvar na pasta do estudo)

1. Escrever o mesmo conteúdo em `doc.md` com YAML: `title`, `subtitle` (escopo · período · empresa · data), `toc-title: "Índice"`, `lang: pt-BR`; seções com `#` e subseções com `##` (sem o bloco de índice e sem a linha de autoria).
2. `pandoc doc.md -f markdown-tex_math_dollars --toc --toc-depth=2 -o raw.docx` (o filtro evita que `R$` vire fórmula).
3. Pós-processar com python-docx:

```python
from docx import Document
from docx.shared import Pt, RGBColor, Cm
from docx.oxml.ns import qn
from docx.oxml import OxmlElement
from docx.enum.text import WD_ALIGN_PARAGRAPH
d=Document('raw.docx'); OUT='Documentacao_Estudo_<Nome>.docx'
sec=d.sections[0]; sec.page_width=Cm(21); sec.page_height=Cm(29.7)
for m in ('left_margin','right_margin','top_margin','bottom_margin'): setattr(sec,m,Cm(2))
for st in d.styles:
    try:
        if st.font is not None:
            st.font.name='Arial'; rpr=st.element.get_or_add_rPr(); rf=rpr.find(qn('w:rFonts'))
            if rf is None: rf=OxmlElement('w:rFonts'); rpr.append(rf)
            for a in ('w:ascii','w:hAnsi','w:cs','w:eastAsia'): rf.set(qn(a),'Arial')
            for a in ('w:asciiTheme','w:hAnsiTheme','w:cstheme','w:eastAsiaTheme'):
                if rf.get(qn(a)) is not None: del rf.attrib[qn(a)]
    except Exception: pass
d.styles['Normal'].font.size=Pt(10.5)
for n,sz,col in (('Title',22,'000000'),('Subtitle',11,'555555'),('Heading 1',16,'0E11A8'),('Heading 2',12.5,'333F48')):
    try: s=d.styles[n]; s.font.size=Pt(sz); s.font.color.rgb=RGBColor.from_string(col); s.font.bold=n!='Subtitle'
    except KeyError: pass
def shade(c,h):
    p=c._tc.get_or_add_tcPr(); s=OxmlElement('w:shd'); s.set(qn('w:val'),'clear'); s.set(qn('w:color'),'auto'); s.set(qn('w:fill'),h); p.append(s)
def borders(t):
    pr=t._tbl.tblPr; b=OxmlElement('w:tblBorders')
    for e in ('top','left','bottom','right','insideH','insideV'):
        x=OxmlElement('w:'+e); x.set(qn('w:val'),'single'); x.set(qn('w:sz'),'4'); x.set(qn('w:color'),'8D979D'); b.append(x)
    o=pr.find(qn('w:tblBorders'))
    if o is not None: pr.remove(o)
    pr.append(b)
for t in d.tables:
    borders(t)
    for c in t.rows[0].cells:
        shade(c,'333F48')
        for p in c.paragraphs:
            for r in p.runs: r.font.color.rgb=RGBColor(255,255,255); r.font.bold=True
    for row in t.rows:
        for c in row.cells:
            for p in c.paragraphs:
                p.paragraph_format.space_after=Pt(2)
                for r in p.runs: r.font.size=Pt(9)
s=d.tables[-1]; h=s.rows[0].cells
for a,b in ((0,1),(2,3),(4,5)):
    m=h[a].merge(h[b])
    for p in m.paragraphs[1:]:
        if not p.text.strip(): p._element.getparent().remove(p._element)
for c in s.rows[1].cells:
    for p in c.paragraphs:
        p.alignment=WD_ALIGN_PARAGRAPH.CENTER
        for r in p.runs: r.font.bold=True; r.font.size=Pt(10)
for row in s.rows[2:]: row.height=Cm(1.0)
for p in d.paragraphs:
    if p.style.name=='Heading 1' and (p.text.startswith('Objetivo') or p.text.startswith('Controle')):
        p.paragraph_format.page_break_before=True
uf=OxmlElement('w:updateFields'); uf.set(qn('w:val'),'true'); d.settings.element.append(uf)
d.save(OUT)
```

4. Converter para PDF com LibreOffice e olhar as páginas (o índice só aparece preenchido ao abrir no Word, por causa do updateFields).
5. Salvar o .docx na pasta do estudo (a pasta de entregáveis indicada) e enviar o arquivo no chat.

## Entrega

Enviar os cinco entregáveis no chat: .html, _mobile.html, .xlsx (com Dashboard), .docx e validar_<estudo>.py + .bat. Resposta curta: link do doc, nomes dos arquivos e onde salvar, placar da validação e qualquer pendência de decisão que aparece nos pontos de atenção.