# Cognitive Memory Agents — Evidências de funcionamento

> Conferência de fechamento — 22/11/2026

[← Voltar ao índice geral de evidências](../README.md) · [Manual do professor](../../docs/manual-professor.md)

## 🎬 Vídeo de demonstração

**[▶️ Assistir ou baixar o vídeo de demonstração](demonstracao.mp4)**

| Informação | Detalhes |
|---|---|
| Duração | 4 min 59,75 s |
| Resolução | 1920 × 1080 (Full HD) |
| Taxa de quadros | 60 FPS |
| Áudio | Estéreo |
| Gravação | 22/11/2026 |

A gravação apresenta a preparação do ambiente, o chat, as memórias e os relatórios em tela inteira. Foi confirmada como definitiva pelo responsável pela gravação, permanecendo sujeita à revisão coletiva. O vídeo não substitui o CI da tag.

[Consultar hashes, duração e procedência do vídeo](video-proveniencia.json).

## 📂 Acesso rápido às evidências

| Evidência | Arquivo |
|---|---|
| Demonstração | [Vídeo MP4](demonstracao.mp4) |
| Validação funcional | [Resumo das verificações](percurso-resumo.json) |
| Instalação | [Registro do ambiente](instalacao.json) |
| Preparação | [Log](preparo.log) |
| Execução real | [Percurso HTTP — dados brutos](percurso-http.jsonl) |
| Reprodução | [Script de verificação](verificar-percurso.py) |
| Avaliação P6 | [Fechamento P6](../fechamento-p6-20261121/) |
| Interface | [Consolidação da interface](../consolidacao-interface-20261120/) |
| Informações antigas | [Análises](../informacao-antiga-20261121/) |
| Integridade | [Manifesto SHA256](manifesto-sha256.json) |

Este pacote complementa as evidências de 18–21/11. Não substitui os brutos experimentais nem representa revisão humana, tag ou envio ao professor.

## ✅ Validação funcional

**19 verificações aprovadas, nenhuma falha.**

O percurso em ambiente isolado incluiu extração de memórias, nova sessão, recuperação por modelo real, atualização, reinício da API, persistência, isolamento, esquecimento e pergunta geral.

Consulte o [resumo](percurso-resumo.json), o [percurso HTTP com data/hora e dados fictícios](percurso-http.jsonl), o [registro do ambiente](instalacao.json) e o [log de preparo](preparo.log).

Não é uma nova P6 nem uma medição de qualidade em larga escala. Não houve captura visual nova do percurso automatizado.

## 📊 Conferência experimental offline

| Item conferido | Quantidade |
|---|---:|
| Execuções P6 | 5 |
| Pares experimentais | 100 |
| Relatórios com consumos e médias | 14 |
| Análises adicionais com originais e hashes | 14 |

Nenhum modelo foi chamado durante a conferência offline. Os resultados dessa conferência estão em [conferencia-offline.json](conferencia-offline.json).

## 🛠️ Reprodução

### Instalação isolada e percurso real

Foram utilizadas fontes da aplicação iguais às integradas na `master`, projeto `cma-fechamento-20261122`, porta `18022` e volumes novos de banco, credenciais e modelo. Imagens e camadas de dependências puderam usar cache; os pesos foram preparados no novo volume. O serviço habitual do usuário não foi reiniciado nem teve seus volumes removidos.

Antes de repetir, confira que o nome e a porta não pertencem a uma instalação a preservar. Na raiz do checkout correspondente à PR de fechamento:

```powershell
$env:CMA_PORT='18022'
docker compose --env-file .env.example -p cma-fechamento-20261122 up -d --build
python -B evidencias/fechamento-entrega-20261122/verificar-percurso.py
```

O script exige `httpx`, já incluído nas dependências do projeto, e cria os arquivos de saída sem sobrescrever registros existentes. Para outra execução, use uma cópia do script em nova pasta e altere projeto e porta explicitamente.

### Conferência offline

```powershell
python -B evidencias/fechamento-p6-20261121/recalcular.py
python -B evidencias/consolidacao-interface-20261120/recalcular.py
python -B evidencias/informacao-antiga-20261121/conferir.py
```

## 🔒 Integridade e rastreabilidade

### Procedência do vídeo

O terminal mostra o commit `38e34e2bf375757f419a25d86676bc37f39caa6c`; a árvore dessa versão foi integrada à `master` pela [PR #45](https://github.com/codezeck/cognitive-memory-agents/pull/45).

Foram removidas somente pausas na abertura e no encerramento, preservando os intervalos originais 1,20–2,45 s e 2,85–301,35 s. Não houve aceleração, recorte da tela ou alteração dos resultados. O original permanece preservado pelo usuário. A cópia publicada foi decodificada integralmente sem erro.

[Hashes, duração e descrição da edição](video-proveniencia.json).

### Referência documental e correção

Referência documental inicial da [PR #46](https://github.com/codezeck/cognitive-memory-agents/pull/46): `bb3c659b5a01af19ccf677fb69ad732510c47895`.

O manifesto da P6 de 21/11 exigia `__pycache__/recalcular.cpython-313.pyc`, um cache que não é distribuído pelo Git. A exigência foi removida; relatórios, julgamentos, tokens e demais hashes foram preservados. A conferência passou sem esse cache e os três comandos de conferência offline foram acrescentados ao CI para evitar regressão em checkout limpo.

[Manifesto deste pacote](manifesto-sha256.json).

**Nota sobre o README e o manifesto preservado:** a entrada `README.md` do manifesto registra a versão anterior à reorganização desta documentação, com SHA256 `c885ff6558008e4646f43697b7d0e9f73aa9209d563910bc1dc1631f65e25d66`. Ela não valida os bytes do README reorganizado. A versão correspondente pode ser consultada em [README original no commit 827e01c](https://github.com/codezeck/cognitive-memory-agents/blob/827e01c10851cef568d4b243f6d9356fa937442f/evidencias/fechamento-entrega-20261122/README.md) ou recuperada, sem alterar o checkout, com:

```powershell
git show 827e01c10851cef568d4b243f6d9356fa937442f:evidencias/fechamento-entrega-20261122/README.md
```

O manifesto não foi atualizado: os hashes históricos e todos os demais arquivos do pacote permanecem preservados. A conferência do README histórico deve usar os bytes do blob Git, sem conversão de fim de linha pelo terminal.

## 📋 Situação registrada no fechamento de 22/11/2026

Na data deste registro, permaneciam pendentes:

- Aprovação humana da [PR #47](https://github.com/codezeck/cognitive-memory-agents/pull/47).
- Revisão coletiva da pesquisa, referências e interpretações dos históricos.
- Parecer complementar do baseline quando utilizado.
- Integração revisada, tag `v1.0`, CI verde e captura da tag.
- Apresentação, defesa e envio no canal do professor.

A publicação desta atualização não equivale a esses atos. Esta seção registra a situação histórica do fechamento, não uma verificação do estado atual do repositório.

## Atualização de situação — 03/12/2026

A lista anterior é histórica. A PR #47 foi integrada no commit `7ec26a869effed32d1d3b044ddddd0b32a68a86f`; a tag `v1.0` já existe nesse commit e seu [CI foi aprovado](https://github.com/codezeck/cognitive-memory-agents/actions/runs/45093205607). A tag não foi modificada. O CI da tag não substitui a verificação de commits posteriores da `master`.

Revisão coletiva, aprovação humana específica, parecer complementar do baseline quando utilizado, captura do CI da tag, apresentação/defesa e envio não estão comprovados por essa integração. O vídeo segue sujeito à revisão da equipe antes do envio. Consulte a [situação do índice geral](../README.md) e os [runs do workflow](https://github.com/codezeck/cognitive-memory-agents/actions/workflows/tests.yml).
