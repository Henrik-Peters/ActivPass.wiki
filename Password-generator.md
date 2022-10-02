## Generator
Randomly generated passwords are particularly secure and can be generated
with the integrated password generator. The random generator is cryptographically
secure. It should not be possible to generate the same password later if
the state of the random generator is known.

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/password-generator.svg|width=900px]]

For the generated password, the password strength rating is displayed immediately.
The length of the password to be generated can be entered or adjusted via the slider.
In addition, some character groups can be switched on or off for generation.
The meaning of the options is as follows:

* Capital letters [A-Z]
* Lowercase letters [a-z]
* Digits [0-9]
* Symbols [!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~]
* Spaces [ ]

In general a bigger set of characters is more secure. In principle, therefore, as
many of these string options as possible should be activated. However, some systems
may not support special characters. Spaces are turned off by default because spaces
can often cause problems when copying, pasting, or writing down by hand.

## Considerations for generated passwords
Generated passwords have some special properties you might want to consider. There
is no perfectly safe random number generator. Therefore, it may be a good idea to
manually make a small change to the generated password. Even if only one character
is changed, later attacks due to security problems in the random number generator
are no longer possible. Other properties of generated passwords are:

* Especially important is the length of a password as the brute force complexity increases exponentially
* People never create truly random strings, generated passwords do not have this disadvantage
* In a good password, the occurring characters are completely random, that means they have the same probability to occur
* Parts of words or phrases in passwords are generally rather insecure because they are not random sequences
* If you use a password manager, it doesn't really matter how good you are at remembering passwords