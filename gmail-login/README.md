# Orbit — Gmail-verificatie

Een stijlvolle inlogpagina voor **alleen Gmail-adressen**. Bezoekers krijgen een eenmalige code van 6 cijfers per e-mail en worden pas na succesvolle verificatie ingelogd.

## 1. Supabase instellen (gratis startplan beschikbaar)

1. Maak een project aan via [supabase.com](https://supabase.com/).
2. Open **Project Settings → API**.
3. Kopieer de **Project URL** en de **anon/public key**.
4. Open `gmail-login/index.html` in GitHub en vervang:
   - `VUL_HIER_JE_SUPABASE_PROJECT_URL_IN`
   - `VUL_HIER_JE_SUPABASE_ANON_KEY_IN`
5. Sla het bestand op. De anon/public key mag in de browser staan; gebruik hier **nooit** de service_role key of een databasewachtwoord.

## 2. E-mailcode instellen

1. Open in Supabase **Authentication → Providers → Email** en zorg dat e-mailauthenticatie aanstaat.
2. Open **Authentication → Email Templates → Magic Link** (de e-mailtemplate die door OTP wordt gebruikt).
3. Zet in de template de code op `{{ .Token }}` en maak duidelijk dat het om een 6-cijferige verificatiecode gaat. Gebruik niet alleen een magic-link als je een code wilt.
4. Voor betrouwbare verzending naar Gmail-adressen: open **Project Settings → Authentication → SMTP Settings** en stel een eigen SMTP-provider in. Je kunt Gmail SMTP gebruiken met `smtp.gmail.com`, poort `587`, je Gmail-adres en een Google **app-wachtwoord** (met 2-stapsverificatie ingeschakeld). Bewaar SMTP-inloggegevens uitsluitend in Supabase, nooit in GitHub. Een gespecialiseerde e-mailprovider is geschikter voor productie en hogere verzendvolumes.
5. Stel eventueel een passend e-mailverzendlimiet en CAPTCHA/rate limiting in om misbruik te voorkomen.

## 3. GitHub Pages publiceren

1. Open de repository **Settings → Pages**.
2. Kies **Deploy from a branch**, branch `main`, map `/(root)`.
3. Sla op en wacht tot GitHub Pages klaar is.
4. De bestaande RPG op de hoofdpagina blijft behouden. Orbit staat apart op:

   `https://pantertje1.github.io/Premiumsite/gmail-login/`

5. Voeg deze volledige URL ook toe aan **Supabase → Authentication → URL Configuration → Redirect URLs**.

## Belangrijk

- De pagina weigert adressen die niet eindigen op `@gmail.com`.
- De code wordt door Supabase gegenereerd en gecontroleerd; de website verzint of accepteert geen eigen codes.
- Zonder de Supabase-instellingen hierboven kan de pagina nog geen echte e-mails versturen. De configuratie is nodig voordat inloggen live werkt.
- De Supabase anon/public key is bedoeld voor browsergebruik. Zet nooit een service-role key, SMTP-wachtwoord of Google app-wachtwoord in de repository.
