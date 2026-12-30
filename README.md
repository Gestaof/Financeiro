# Gestão Financeira Pessoal

Aplicação web inicial em HTML/CSS/JavaScript + Supabase.

## Configuração
1. Crie um projeto no Supabase.
2. Em SQL Editor, execute `supabase/schema.sql`.
3. Em Authentication > Users, crie seu usuário (e-mail e senha).
4. Em Project Settings > API, copie Project URL e publishable/anon key.
5. Cole os dados em `js/config.js`.
6. Publique a pasta no GitHub Pages (Settings > Pages > Deploy from a branch > main > /(root)).

## Importante
- Não coloque a chave `service_role` no navegador.
- A chave publishable/anon é pública por definição; a proteção dos dados depende de RLS.
- O sistema é uma primeira versão funcional. Antes de inserir dados reais, faça testes com valores fictícios e revise backups.
- O cálculo de saldo bancário considera saldo inicial e receitas/despesas vinculadas à conta. Transferências estão registradas em tabela separada, mas a compensação automática nos saldos precisa ser adicionada em uma próxima revisão.
- Compras no cartão somam o valor total lançado para estimar o limite usado; não há ainda geração automática de faturas mensais ou baixa de pagamentos de fatura.
- Amortizações são lançadas separando principal e juros. O registro e a atualização do saldo ocorrem em duas chamadas; para operação financeira crítica, migrar para uma função SQL transacional antes de uso definitivo.
