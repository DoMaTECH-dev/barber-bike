# Barber Bike

Site de agendamento da Barber Bike — Leandro Carneiro.
Desenvolvido por DoMa Tech.

- Site do cliente: `index.html` (sem login; disponibilidade real via Firestore)
- Admin do barbeiro: repositório separado `DoMaTECH-dev/barber-bike-admin`
- Banco: Firebase projeto `barber-bike` — coleções `slots` (disponibilidade pública, sem dados pessoais) e `bookings` (dados do cliente, leitura só do admin)
- Regras de segurança: `firestore.rules`
