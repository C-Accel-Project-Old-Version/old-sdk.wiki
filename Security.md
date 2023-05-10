# Security in the CRIPT Python SDK

It is important to write secure and good code to keep our package vulnerability free.

## Review Process
Within the pull request review process, developers do and continue to be encouraged to look for any security issues/vulnerabilities with the new code being introduced to the project

## CI/CD
The Python SDK implements workflows to check the code for any vulnerabilities and scans packages for any security vulnerabilities as well.

## API
Lastly the API also has validation and security in place as well to validate input and output as another layer of protection

## Contact
If you find any security vulnerabilities please refer to the [Python SDK security policy](https://github.com/C-Accel-CRIPT/Python-SDK/security/policy) for further information and who to contact.


<br /> <br />
---

# General Security Best Practices
## Passwords
- everyone should be using a password manager
    - [bitwarden](https://bitwarden.com/) can be a good option
    - do not use the same password more than once
- always enable 2 FA on every account, even on accounts you rarely use or care less about
    - [authy](https://authy.com/) can be a good option

## Permissions
- Permissions should be on a need to know bases
    - The well known [least privilege principle](https://csrc.nist.gov/glossary/term/least_privilege#:~:text=Definition(s)%3A,needs%20to%20perform%20its%20function.)

## Secure Communication
- For secure communication please download and use software such as [keybase](https://keybase.io/) or [signal](https://signal.org/#signal)
    - [Slack](https://slack.com/), [Zoom](https://zoom.us/), and [Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams/group-chat-software) are NOT a secure ways of communication
    - DO NOT put anything sensitive such as password or authentication inside of slack or anything that is unsecure

## Emails
- Emails should only go back 30 days
    - In case of a hack, users can only gets their hands on 30 days worth of emails instead of everything ever

## Social Engineering
- [Google phishing practice quiz](https://phishingquiz.withgoogle.com/) email training

## Security Keys
- Rotate any security keys

## VPN
- Use VPN whenever possible
    - important to prevent anyone from sniffing anything you are doing

## Secure Computer
- Do not leave USB plugged into your computer for no reason
- Implement updates when needed

## Software Security
- It is important to use code scanning tools and dependency scanning tools to be sure our software is secure and does not have any vulnerabilities

## Staff
- Remove accounts asap when person leaves

## Resources
- [GitHub Repository Security](https://docs.github.com/en/code-security/getting-started/securing-your-repository)
- [Google phishing quiz practice](https://phishingquiz.withgoogle.com/) email training
- [Inside the Breach](https://www.linkedin.com/learning/inside-the-breach)
- [bitwarden](https://bitwarden.com/)
- [authy](https://authy.com/)
- [keybase](https://keybase.io/)
- [Owasp.org](https://owasp.org/)
    - [Owasp top 10 cyber security threats](https://owasp.org/www-project-top-ten/)
    - [Owasp checklist](https://github.com/0xRadi/OWASP-Web-Checklist)
    - [owasp checklist handbook](https://owasp.org/www-project-web-security-testing-guide/assets/archive/OWASP_Web_Application_Penetration_Checklist_v1_1.pdf)