## Resumo

<!-- Em 1 ou 2 linhas: o que muda no comportamento e por que essa mudança entra agora. -->

**Referência:** <!-- Ex.: Closes #123 (se entrou sem issue, descreva o contexto acima) -->

## O que mudou

<!-- Recorte objetivo do diff para acelerar a revisão. -->

- 
- 

## Como testar e validação

<!-- Comandos executados, resultados e passos para quem revisa conferir. -->

- **Validação executada:** <!-- Ex.: testes focados, lint, build, revisão -->
- **Como conferir:** <!-- Passos na interface, rota ou comando -->

<details>
<summary>Evidência visual (opcional para mudanças de UI)</summary>

<!-- Nunca anexe prints com segredos, credenciais ou dados reais de clientes ou pacientes. -->

| Antes | Depois |
| :---: | :---: |
| <!-- print ou vídeo curto --> | <!-- print ou vídeo curto --> |

</details>

## Atenção na revisão

<!-- Marque o que este PR toca. Qualquer fronteira de risco exige teste negativo. -->

- [ ] **Fronteira de risco:** tenant, autorização/papéis, rota pública, LGPD, concorrência ou financeiro
- [ ] **Banco de dados:** migration, schema ou backfill (compatível com código em produção)
- [ ] **Ambiente / Infra:** nova variável de ambiente, secret, fila, cron ou mudança de deploy
- [ ] **Breaking change:** contrato de API, webhook, evento ou fluxo já usado por clientes

<!-- Acima de 800 linhas de produção, descomente e preencha para o guard de tamanho:
Tamanho: <motivo pelo qual este PR não pôde ser fatiado>
-->

---

### Antes de integrar

- [ ] Checks da CI verdes conferidos manualmente
- [ ] Revisão concluída e achados críticos resolvidos
- [ ] Issue fechada e meta atualizada na mesma entrega (quando aplicável)
- [ ] Sem segredo, credencial ou dado real de cliente ou paciente (código, fixtures, logs ou prints)
