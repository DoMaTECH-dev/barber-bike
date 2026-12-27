# Barber Bike

Site de agendamento da Barber Bike — Leandro Carneiro.
Desenvolvido por DoMa Tech.

- Site do cliente: `index.html` (sem login; disponibilidade real via Firestore)
- Admin do barbeiro: `admin/index.html` (acesso só acrescentando `/admin` ao endereço; sem link no site do cliente)
- Banco: Firebase projeto `barber-bike` — coleções `slots` (disponibilidade pública, sem dados pessoais) e `bookings` (dados do cliente, leitura só do admin)
- Regras de segurança: `firestore.rules`

O login temporário do admin é o e-mail da DoMa Tech definido nas regras e no
painel. A senha é criada/gerenciada fora do repositório; depois da entrega, o
cliente pode trocar o e-mail do admin (atualizar `firestore.rules` e
`admin/index.html`).
