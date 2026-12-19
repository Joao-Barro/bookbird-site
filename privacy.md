# FocusReader privacy policy

Last updated: 19 December 2026

FocusReader is made by Tucano Labs. This page says what the app does with your data.


## The short version

Your books, your summaries, your place in each book and your settings stay on your phone. FocusReader has no
sign-up, no ads and no analytics. We, the makers, receive a book's text only when you pay us to summarize it, and
we keep no copy of it.

## The voice

The voice runs on your phone. No text is sent anywhere to be read aloud.

The voice itself is downloaded once, after you agree, from Hugging Face, where its makers publish it. As with any
download, that server sees your IP address. See the [Hugging Face privacy policy](https://huggingface.co/privacy).

## Summaries

Summaries are optional. They are written only when you ask for them on a book.

**With FocusReader Pro or a book credit**, the app sends the text, title and author of that book to our summary
service. It runs on Google Cloud and uses Google's Gemini model through Vertex AI, which does not use the text to
train its models ([Vertex AI data governance](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance)).
The service returns the summaries to your phone and keeps no copy of the text. It keeps a record of which books
you unlocked and how much summarizing you used, under the random id described below, so that your purchases work.

**With your own AI account**, the app sends the same text from your phone to the service you picked:

- OpenRouter: [privacy policy](https://openrouter.ai/privacy)
- Google Gemini API: [terms](https://ai.google.dev/gemini-api/terms)
- OpenAI API: [privacy policy](https://openai.com/policies/privacy-policy)

That service's terms apply to what it receives. Your key for it is kept in the secure storage of your phone
(Keychain on iPhone, Keystore on Android) and is sent only to that service.

## Purchases

Purchases go through the App Store or Google Play. RevenueCat keeps track of them for us
([privacy policy](https://www.revenuecat.com/privacy)). They know a random id that the app makes, the purchases
made under it and the country of your store account; never your name or email. Your payment details stay with
Apple or Google.

## Backups

If you back up your iPhone with iCloud or a computer, your library is part of that backup, under your own Apple
account. The voice and the generated audio are left out, because the app can make them again.

On Android the app keeps its data out of Google backups.

## Removing your data

Deleting a book in the app removes its text, summaries, audio and your place in it. Deleting the app removes
everything it stored on the phone.

## Children

FocusReader is not directed at children under 13 and collects no data from anyone.

## Contact

Questions about this policy: [info@tucanolabs.net](mailto:info@tucanolabs.net).
