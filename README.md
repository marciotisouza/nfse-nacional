# nfse-nacional

Cliente Node.js/TypeScript para a **NFS-e Nacional** (Sefin Nacional / ADN — padrão obrigatório para o
Simples Nacional desde 01/11/2026): emissão de DPS, recuperação sem duplicar, consulta, cancelamento e
**DANFSe (PDF) local** no leiaute DANFSe v2.0. Assinatura XMLDSig e mTLS com certificado A1.

Extraído de um sistema em produção (emissão real em 11/2026). Pacote irmão:
[nfse-sp](https://github.com/marciotisouza/nfse-sp) (webservice da Prefeitura de São Paulo).

## Requisitos

- Node.js >= 18 (testado no 22)
- Certificado A1 (`.pfx`/`.p12`) do CNPJ do prestador
- Opcional: `puppeteer` para gerar o PDF do DANFSe localmente (`npm i puppeteer`)

## Instalação

```bash
npm install github:marciotisouza/nfse-nacional
```

## Uso

```ts
import { NfseNacionalClient } from 'nfse-nacional'

const nfse = new NfseNacionalClient({
  pfxBuf: Buffer.from(process.env.CERT_BASE64!, 'base64'),
  pfxSenha: process.env.CERT_SENHA!,
  cnpjPrestador: '00000000000000',
  codMunicipio: '3550308',   // IBGE do município do prestador
  ambiente: 2,               // 1 = produção, 2 = produção restrita
})

const r = await nfse.emitir({
  serie: '3',                // série exclusiva deste sistema
  nDps: 1001,                // único na série — grave ANTES de emitir
  competencia: '2026-11-05',
  tomador: { cnpj: '...', nome: '...', endereco: { codMunicipio, cep, logradouro, numero, bairro } },
  servico: { codTribNacional: '010101', codTribMunicipal: '001', codNbs: '115022000', descricao: '...' },
  valores: { valor: 100, totTrib: { municipal: 2.01 } },
})
// r: { sucesso, erros, idDps, chaveAcesso, numero, xml, recuperada, xmlDps }

const { pdf, oficial } = await nfse.danfse(r.chaveAcesso!, r.xml)   // ADN ou PDF local
await nfse.cancelar(r.chaveAcesso!, 1, 'Erro na emissao da nota fiscal de servico')
```

Exemplo completo: [`examples/emitir.ts`](examples/emitir.ts).

### Tributos aproximados e IBS/CBS

`valores.totTrib` aceita uma das formas do XSD (`totTrib` é uma *choice*):

| Entrada | XML gerado |
|---------|------------|
| `{ federal, estadual, municipal }` (padrão, valores em R$) | `<vTotTrib>` |
| `{ percentual: { federal, estadual, municipal } }` | `<pTotTrib>` |
| `{ simplesNacional: 18.05 }` (alíquota do Simples, %) | `<pTotTribSN>` |
| `{ indicador: 0 }` | `<indTotTrib>` |

> **ME/EPP (`opSimpNac = 3`)**: a Sefin recusa `indicador` (E0712: "Para ME/EPP o indicador de informação de valor total de tributos não pode ser informado"). Use `{ simplesNacional: <alíquota %> }` (`pTotTribSN`); `{ indicador }` serve só para os demais regimes.

Grupo IBS/CBS da Reforma Tributária (opcional em 2026; ausente = grupo omitido):

```ts
ibsCbs: { cst: '000', cClassTrib: '000001', cIndOp: '030101' }   // indDest padrão 0 (destinatário = tomador)
```

A DPS só informa a classificação (`indFinal`, `cIndOp`, `indDest`/`dest`, `CST`, `cClassTrib`). Base de cálculo,
alíquotas e valores de IBS/CBS são calculados pela Sefin e voltam em `infNFSe/IBSCBS` — o DANFSe local exibe esses
valores quando presentes.

O grupo muda com o leiaute: no NT-009, `finNFSe` fica em `infDPS` e `CST`/`cClassTrib` direto em `trib`; no anterior
(produção em 11/2026), `<finNFSe>0</finNFSe>` e `<indFinal>` abrem o `IBSCBS`, `cIndOp` é obrigatório e
`CST`/`cClassTrib` vão em `trib/gIBSCBS`. A lib escolhe por `leiauteNt009`.

### ISS retido e alíquota (`pAliq`)

```ts
valores: { valor: 100, tpRetISSQN: 2, pAliq: 2.5 }   // retido pelo tomador, alíquota de 2,5%
```

`valores.pAliq` é a alíquota do ISSQN em % (maior que 0, até 5, no máximo 2 casas). Ausente = não vai no XML.

- **ME/EPP com ISS pelo Simples** (`opSimpNac` 3, `regApTribSN` 1): obrigatória com retenção, mínimo 1,8 (E0621/E0628);
  sem retenção não informe (E0625/E0631).
- **MEI**, `tribISSQN` diferente de 1 ou `regEspTrib` diferente de 0: não informe (E0600, E0602, E0604).
- **Demais casos**: depende do convênio do município de incidência (ativo = não informe; sem convênio = informe).

A lib lança erro `[dps] ...` antes do envio nas regras que não dependem do convênio, exceto `pAliq` informada por
ME/EPP sem retenção, que a Sefin rejeita.

## API do cliente

| Método | O que faz | Endpoint da Sefin/ADN |
|---|---|---|
| `emitir(dados, { teste? })` | Monta, assina e envia a DPS; recupera a nota se já existir | `POST /nfse` (+ `GET /dps/{id}`, `GET /nfse/{chave}`) |
| `montarDps(dados)` | Só monta e assina (XML da DPS) | — |
| `consultar(chave)` | XML e número da NFS-e | `GET /nfse/{chave}` |
| `chavePorDps(serie, nDps)` | Chave da nota gerada por uma DPS | `GET /dps/{id}` |
| `cancelar(chave, motivo, justificativa)` | Evento e101101 | `POST /nfse/{chave}/eventos` |
| `consultarCancelamento(chave)` | XML do evento de cancelamento | `GET /nfse/{chave}/eventos/101101/1` |
| `danfse(chave, xml?, opcoes?)` | PDF: oficial do ADN ou gerado localmente | `GET {adn}/danfse/{chave}` |
| `idDps(serie, nDps)` | Id da DPS | — |
| `certificado({ diasAviso? })` | Dados e validade do A1, `cnpjConfere` | — |
| `distribuicaoDfe(ultimoNsu?, cnpj?)` | Até 50 NFS-e/eventos em que o CNPJ é parte (emitidas e recebidas) | `GET {adn}/contribuintes/DFe/{nsu}` |

Baixo nível (exportados): `montarXmlDps`, `montarXmlCancelamento`, `assinarXml`, `enviarDps`,
`consultarNfse`, `consultarChavePorDps`, `enviarEvento`, `consultarEvento`, `baixarDanfse`, `distribuicaoDfe`,
`gerarDanfseHtml`, `gerarDanfsePdf`, `extrairPemTls`, `extrairDadosCertificado`, `verificarCertificado`.

## Certificado (dados e validade)

```ts
const info = nfse.certificado({ diasAviso: 30 })
// { titular, cnpj, cpf, emissor, numeroSerie, validoDe, validoAte,
//   diasRestantes, expirado, vencendo, aindaNaoValido, cnpjConfere }
if (info.expirado || info.vencendo || !info.cnpjConfere) alertar(info)
```

Também como função solta: `verificarCertificado(pfxBuf, senha, { diasAviso })`. CNPJ/CPF são lidos do
subjectAltName ICP-Brasil (OIDs 2.16.76.1.3.x) ou do CN. Senha incorreta ou arquivo inválido lança erro.

## Impressão (DANFSe)

O ADN (`adn.nfse.gov.br/danfse`) fica fora do ar com frequência. `danfse()` tenta o oficial e, se não vier,
gera um PDF local reproduzindo o **DANFSe v2.0** (logo, QR Code de consulta pública
`https://www.nfse.gov.br/ConsultaPublica/?tpc=1&chave=...`, todas as seções), em uma página A4.

- `gerarDanfseHtml(xml)` — só o HTML (sem puppeteer; converta com o motor que quiser).
- `gerarDanfsePdf(xml, { browser?, executablePath? })` — PDF via puppeteer. Passe um `browser` aberto para
  gerar em lote sem relançar o Chromium. Em servidor Linux sem Chrome, o Chromium do puppeteer precisa
  de `libgbm1` e `libasound2`.
- Nome do município: API do IBGE (com cache); passe `nomeMunicipio` para usar outra fonte.

## Pontos importantes

- **Idempotência**: (série, nDPS) identifica a DPS. Grave o nDPS antes de enviar e reutilize-o em
  reenvios: a Sefin responde E0014 e `emitir` recupera a nota existente (`recuperada: true`).
  A Sefin às vezes demora mais de 60 s e gera a nota mesmo assim — por isso o timeout padrão é 40 s.
- **Série por emissor**: outro sistema emitindo para o mesmo CNPJ (ex.: contabilidade) precisa usar
  outra série. A Sefin **não** impede a mesma prestação em séries diferentes — controle a duplicidade.
- **Reemissão após cancelar** exige outro nDPS.
- **Leiaute NT-009 / versão 1.02** (`versao="1.02"`, `finNFSe` e `indDest` em `infDPS`, `cNBS` antes de
  `xDescServ`): a produção restrita exige. Em produção, o 1.02 só é aceito no endereço `/v2` (desde 08/12/2026) e o
  `/SefinNacional` só aceita 1.01. `leiauteNt009: true` troca leiaute e endereço juntos; o padrão é true só no
  ambiente 2. Leiaute trocado dá E1235. No 1.02 a chave de acesso (50 posições) pode conter letras.
  Quem usa as funções de baixo nível deve passar `leiauteNt009` também em `ConexaoNacional`.
- **mTLS**: chave/cert PEM extraídos com node-forge (o Node 22 recusa o .pfx legado em
  `https.Agent({ pfx })`); `rejectUnauthorized: false` porque a cadeia ICP-Brasil não está no Node.
- Textos são convertidos para Latin-1 (exigência do XSD) e truncados nos limites.
- Padrões da DPS = prestador do Simples ME/EPP (opSimpNac 3, regApTribSN 1), ISSQN tributável não
  retido, PIS/COFINS CST 00 zerado. Ajuste em `prestador` e `valores` se não for o seu caso.

## Erros comuns

| Código | Causa | Solução |
|---|---|---|
| E1229 | XML sem declaração UTF-8 | Já tratado (`gzipB64` acrescenta) |
| E1235 | Schema | Verificar `leiauteNt009` e os campos |
| E0014 | DPS já processada | `emitir` recupera automaticamente |
| `Unsupported PKCS12 PFX data` | Node 22 + `.pfx` legado | Já tratado (`extrairPemTls`) |

## Licença

MIT
