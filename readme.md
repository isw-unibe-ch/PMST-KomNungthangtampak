# Person Marking in South-Central Trans-Himalayan: Khoirentak Kom

This PARALEX set contains person markers in Khoirentak Kom, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database.
The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard.
For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthgoraphic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labelled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered.

## Additional information specific to Khoirentak Kom

* Tone: Tone is unmarked, as tonal analysis is still pending.

* Mapping between database paradigm labels and Khoirentak descriptive labels based on Aimol 2007:

    * Database label = Language-specific descriptive label
    * fut.aff = future affirmative
    * fut.neg = future negative
    * nfut.aff = simple (present) aspect
    * nfut.neg = simple (present) negative

* These labels are sometimes translated into Meiteilon (the lingua franca of Manipur) and used during elicitation to specify for the consultants which tense/polarity form is requested, see examples given below:

    * 1SG.FA: *ei chatkani* (I will go)
    * 1SG.FN: *ei chatloi* (I will not go)
    * 1SG.NFA: *ei chatle* (I go)
    * 1SG.NFN: *ei chatte* (I didn't go)

* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language (variety) is still not yet described, for the time being, we only use \[a]. This is subject to further phonological analyses.

* Variation in this data set:

    a) informal (spoken/colloquial/fast speech) vs. formal (written/formal/slow or elaborate speech): According to the language consultants, the informal forms are used in daily colloquial speech, whereas the formal forms are used in formal events like community gatherings, church service etc., and also in written form. See examples below:

    * (1) nuŋ vs. niŋ-uŋ in 1PLE>2/3 future negative constructions

        * 1PLE-2PL.FN
            * hmu-mak-chui-nung (informal)
            * hmu-mak-chui-ning-ung (formal)

        * 1PLE-3PL.FN
            * hmu-mak-hei-nung (informal)
            * hmu-mak-hei-ning-ung (formal)

    * (2) tun vs. tin-chui in 2PLE>1/3 and 3>2PL future negative constructions

        * 2PL-1PLE.FN
            * ei-hmu-mak-tun (informal)
            * ei-hmu-mak-tin-chui (formal)

        * 2PL-3PL.FN
            * hmu-mak-hei-tun (informal)
            * hmu-mak-hei-tin-chui (formal)

        * 3PL-2PL.FN
            * hmu-mak-tun (informal)
            * hmu-mak-tin-chui (formal)

        * 3SG-2PL.FN
            * hmu-mak-tun (informal)
            * hmu-mak-tin-chui (formal)

    b) variation between second person subject markers na- / nan- vs. nani- in 2>1 future and non-future affirmative constructions: Two (younger) consultants pointed out that nani- is often used by some women (and sometimes their children) who are originally from other villages and got married and settled down in Khoirentak. That is why this form is tagged as "dialect variation".

    * 2PL-1PLE.FA
        * nan-hmu-sik-ung (unspecified)
        * nani-hmu-sik (dialect\_var)

    * 2SG-1PLE.FA
        * na-hmu-sik-ung (unspecified)
        * nani-hmu-sik (dialect\_var)

    * 2PL-1SG.NFA
        * nan-hmu-eng (unspecified)
        * nani-hmu (dialect\_var)

    * 2SG-1SG.NFA
        * na-hmu-eng (unspecified)
        * nani-hmu (dialect\_var)

    c) variation between third person subject markers a(n)- vs. ani- in 3>1 future and non-future affirmative constructions: The variant form ani- looks similar to nani- described above, but only in the case of 3>1. However, the consultants are not able to specify exactly who uses it, despite being certain that some speakers do. Therefore, this ani- has been tagged as a "sociolect variant".

    * 3PL-1PLE.FA
        * an-hmu-sik-ung (unspecified)
        * ani-hmu-sik (sociolect\_var)

    * 3SG-1SG.FA
        * a-hmu-sik-eng (unspecified)
        * ani-hmu-sik (sociolect\_var)

    * 3PL-1PLE.NFA
        * an-hmu-ung (unspecified)
        * ani-hmu (sociolect\_var)

    * 3SG-1SG.NFA
        * a-hmu-eng (unspecified)
        * ani-hmu (sociolect\_var)

    d) optional plural in 3PL>1/2/3 in future and non-future negative, and 3PL>3PL in non-future affirmative constructions: According to three consultants (one older speaker and two younger speakers), the third person plural maker -hei can sometimes be dropped in an informal context by some speakers. But for the other two consultants (one older and one younger), -hei is required to make a complete/meaningful sentence. Therefore, the optional plural in this data set is tagged as "informal" and "sociolect", see examples below. This can be a case study for future research.

    * 3PL-1PLE.FN
        * ei-hmu-mak-hei-ning (unspecified)
        * ei-hmu-mak-ning (informal, sociolect\_var)

    * 3PL-2PL.NFN
        * hmu-mak-hei-chui (unspecified)
        * hmu-mak-chui (informal, sociolect\_var)

    * 3PL-3PL.NFA
        * an-hmu-hei (unspecified)
        * an-hmu (informal, sociolect\_var)

    e) free variation between the first person object markers a-, ei- and ani- in 2/3>1 future and non-future negative constructions, see examples below. According to one of the younger consultants, a- seems to have a direct/casual reference, and can be used with friends/peers or younger speakers, whereas ei- seems to have a polite reference and is more appropriate to use while talking to/addressing elder speakers. ani- on the other hand seems to be variant borrowed from another language variety. However, since there was no exact consensus among the consultants, all three forms are tagged as "unspecified", and require further research.

    * 2SG-1PLE.FN
        * ei-hmu-mak-tin (unspecified)
        * a-hmu-mak-tin (unspecified)
        * ani-hmu-mak-tin (unspecified)

    * 3SG-1SG.FN
        * a-hmu-mak-ning (unspecified)
        * ei-hmu-mak-ning (unspecified)
        * ani-hmu-mak-ning (unspecified)

    * 2SG-1SG.NFN
        * a-hmu-mak-che (unspecified)
        * ei-hmu-mak-che (unspecified)
        * ani-hmu-mak-che (unspecified)

    * 3PL-1PLE.NFN
        * ei-hmu-mak-hei (unspecified)
        * a-hmu-mak-hei (unspecified)
        * ani-hmu-mak-hei (unspecified)

## References

Aimol, Chongom Damrengthang. 2007. A Descriptive Grammar of Kom. PhD thesis. Canchipur: Manipur University.

Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. "A Database of Person Marking in South-central Trans-himalayan". *Journal of Open Humanities Data* 12 (1): 58. <https://doi.org/10.5334/johd.505>.

Kom, Karung Tarun. 2009. A Description of the Kom speech with special emphasis on variation. PhD thesis. Shillong: North-Eastern Hill University.