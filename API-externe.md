## API

**In Dogg-E we use external APIs:**
- GitHub
- MailChimp
- MailJet
- Striped

    - The Github API allows us to create an Issue in the Mobile repos when a user reports a Bug from the mobile application and will be automatically assigned to the referrer of the mobile repos. Additionally the issue will have information about the bug type and also the Bug label.
   - For MailChimp we will use it to retrieve the user's email address for our future email campaigns. We retrieve the email when the user registers and we archive it when he deletes his Dogg-E account.
   - Mailjet allows us to send a temporary password in case the user has forgotten their password.
   - Stripe allows us to make payments for Dogg-E premium subscription.

***

You will find all its configuration files in **src/Config**.

If you want to add an external API you will have to initialize it here.

Here you find an example configuration for GitHub API. We initialize the API here to use it in the project just by importing it.

<img width="461" alt="Capture d’écran 2022-12-04 à 14 45 27" src="https://user-images.githubusercontent.com/71248174/205494143-c47a9d2b-0e07-4490-8944-0b18f554945e.png">
