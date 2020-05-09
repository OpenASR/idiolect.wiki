## Speech Recognition

ASR is supported by [CMU Sphinx](https://github.com/cmusphinx/sphinx4/) and [Amazon Lex](https://aws.amazon.com/lex/). All recognition is offline by default.

### Speech-to-Text

Whether Lex manages to resolve and fulfill an intent or not, it will still return the recognised utterance in text ([unless it did not hear anything at all](https://github.com/OpenASR/idear/issues/40)).
[`LexASR`](https://github.com/OpenASR/idear/blob/master/src/main/java/org/openasr/idear/asr/awslex/LexASR.kt) and
[`CMUSphinxASR`](https://github.com/OpenASR/idear/blob/master/src/main/java/org/openasr/idear/asr/cmusphinx/CMUSphinxASR.kt)
provide a method `waitForUtterance()` which blocks until the speech to text service returns a string. 

### NLP - Text to Action

If Lex _does_ manage to resolve and fulfill (to the point where it delegates to client-side fulfillment) an intent by 
invoking a Lamba function then [`LexRecognizer`](https://github.com/OpenASR/idear/blob/master/src/main/java/org/openasr/idear/asr/awslex/LexRecogniser.kt)
notifies a `NlpResultListener` that the request has been fulfilled or failed etc.

[`NlpProvider`](https://github.com/OpenASR/idear/blob/master/src/main/java/org/openasr/idear/nlp/NlpProvider.kt)
defines a method `processUtterance()` which takes a string utterance and context. 
[`LexNlp`](https://github.com/OpenASR/idear/blob/master/src/main/java/org/openasr/idear/nlp/lex/LexNlp.kt)
implements `NlpProvider` and notifies the `NlpResultListener`. 

## Text-to-Speech

TTS is supported by [MaryTTS](https://github.com/marytts/marytts) and [Amazon Polly](https://aws.amazon.com/polly/). Speech synthesis is offline by default.