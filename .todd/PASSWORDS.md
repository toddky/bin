# Password Rules

Read this file when code sets, stores, checks, or ships a password: a login, a password reset, a default account, seed data, a test fixture, or an example config. The rules for passing and printing secrets are in CODE_REVIEW.md under CR-I.

Each rule has the same structure as the rules in CODE_REVIEW.md. The first sentence says exactly what counts as a violation. The second says when the rule is followed, including when the code has nothing the rule applies to. Then comes why.

## Most common passwords

Attackers try these first. NordVPN's 2026 list of the most common U.S. passwords, built from breaches, malware, and dark-web dumps exposed between September 2025 and September 2026 [1]:

1. `123456`
2. `password`
3. `admin`
4. `12345678`
5. `Password`
6. `123456789`
7. `1234`
8. `user@123`
9. `12345`
10. `Password1`

### By year

Top 10 by year. 2011 to 2019 are SplashData's lists, from leaked passwords mostly in North America and Western Europe; 2026 is NordPass's list [3]. Wikipedia has no lists for 2020 to 2025.

| Rank | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `password` | `password` | `123456` | `123456` | `123456` | `123456` | `123456` | `123456` | `123456` | `123456` |
| 2 | `123456` | `123456` | `password` | `password` | `password` | `password` | `password` | `password` | `123456789` | `admin` |
| 3 | `12345678` | `12345678` | `12345678` | `12345` | `12345678` | `12345` | `12345678` | `123456789` | `qwerty` | `12345678` |
| 4 | `qwerty` | `abc123` | `qwerty` | `12345678` | `qwerty` | `12345678` | `qwerty` | `12345678` | `password` | `123456789` |
| 5 | `abc123` | `qwerty` | `abc123` | `qwerty` | `12345` | `football` | `12345` | `12345` | `1234567` | `1234` |
| 6 | `monkey` | `monkey` | `123456789` | `123456789` | `123456789` | `qwerty` | `123456789` | `111111` | `12345678` | `12345` |
| 7 | `1234567` | `letmein` | `111111` | `1234` | `football` | `1234567890` | `letmein` | `1234567` | `12345` | `password` |
| 8 | `letmein` | `dragon` | `1234567` | `baseball` | `1234` | `1234567` | `1234567` | `sunshine` | `iloveyou` | `Aa123456` |
| 9 | `trustno1` | `111111` | `iloveyou` | `dragon` | `1234567` | `princess` | `football` | `qwerty` | `111111` | `Pass@123` |
| 10 | `dragon` | `baseball` | `adobe123` | `football` | `baseball` | `1234` | `iloveyou` | `iloveyou` | `123123` | `1234567890` |

`adobe123` in 2013 comes from that year's Adobe breach [3]. The 2026 lists differ by compiler: NordPass's list in this table and NordVPN's U.S. list above share 7 of their top 10. Wikipedia also has single-year lists from Keeper (2016), the UK National Cyber Security Centre (2019), and Huntress (2026) [3].

### Pop culture

The 2026 report lists passwords built from pop culture, such as `minecraft`, `skibiditoilet`, and `Slayer007` [1]. A name, a word, and a short number is a common pattern, not a strong one.

## PW-A: Passwords in code

### PW-A1: No Common Password As A Default
A violation is a password from a common-password list, or one built the same way (a word or name plus a few digits or a symbol), used as a default credential, in seed data, in an example config, or in a test fixture that a real deployment could reach. The rule is followed when every such password is generated at install or test time, or read from the environment or a secret store, and the account refuses to start or log in until it is set. Code that ships no passwords follows the rule. Why: attackers try `admin`/`admin` and the list above before anything else, so a default from it is a working login on every install nobody changed.

### PW-A2: Check New Passwords Against A Blocklist
A violation is code that accepts a new or reset password after checking only its length and which kinds of characters it has. The rule is followed when the password is also checked against a list of common and breached passwords, and the user is told it was rejected for being common. Code that never sets a password follows the rule. Why: `Password1` and `user@123` are both in the top 10 [1], yet `Password1` passes "8 characters with an upper-case letter and a digit", and `user@123` passes "8 characters with a symbol and a digit". NIST requires the blocklist check and forbids rules on character kinds [2].

## References

1. Ally Childress, ["These Are the Most Easily Hacked Pop-Culture Passwords [2026]"](https://www.rd.com/article/most-hacked-pop-culture-passwords-2026/), Reader's Digest, updated 2026-11-30. It reports NordVPN's annual list and gives no counts for any password.
2. [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html), Password Verifiers: verifiers "SHALL compare the prospective secret against a blocklist" and "SHALL NOT impose other composition rules".
3. Wikipedia, [List of the most common passwords](https://en.wikipedia.org/wiki/List_of_the_most_common_passwords), the SplashData and NordPass tables.
