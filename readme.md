# Person Marking in South-Central Trans-Himalayan: Nungthangtampak Kom

This PARALEX set contains person markers in Nunthangtampak Kom, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database. The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard. For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthgoraphic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labeled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered.

## Additional information specific to Nunthangtampak Kom

* Tone: Tone is unmarked, as tonal analysis is still pending.
* Mapping between database paradigm labels and Nungthangtampak descriptive labels based on Aimol 2007:

  * Database label = Language-specific descriptive label
  * fut.aff = future affirmative
  * fut.neg = future negative
  * nfut.aff = simple (present) aspect
  * nfut.neg = simple (present) negative

* These labels are sometimes translated into Meiteilon (the lingua franca of Manipur) and used during elicitation to specify the consultants of the four tense/polarity forms, see examples given below:

    * 1SG.FA	*ei chatkani* (I will go)
    * 1SG.FN	*ei chatloi* (I will not go)
    * 1SG.NFA	*ei chatle* (I go)
    * 1SG.NFN	*ei chatte* (I didn't go)

* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language (variety) is still not yet described, for the time being, we only use \[a]. This is subject to further phonological analysis.

* Variation in this data set:
  a)  formal (unfused) vs. informal (fused) in future and non-future negative paradigms: According to the language consultants, the informal fused forms are used in daily colloquial speech, whereas the unfused forms are slow-elaborate/hyperarticulated speech used in formal events like community gatherings, church service etc., and also in written form.

  * e.g., mak-ung vs. mung, mu-ang vs. mung and mak-ai vs. mai

    1PLE-2PL.FN na-mu-ang-mak-ung (formal) na-mung-mung (informal)

    1PLE-2PL.NFN na-mu-mak-ung-chui (formal) na-mu-mung-chui (informal)

    3PL-1PLE.FN na-mu-ang-mak-ai (formal) na-mung-mak-ai (informal) na-mung-mai (informal)

  b)  variation between the SAP\_O markers na- and ni- in the affirmative paradigm: Based on the metadata of Nungthangtampak, the two younger speakers often use na-, whereas the two older speakers mostly use ni-. However, all the consultants said that na- and ni- can be used interchangeably. So, both forms are currently tagged as "unspecified".

  * 2PL-1PLE.FA nan-na-mu-ang-ung (formal) vs. nan-ni-mu-ang-ung (formal)
  * 3PL-2SG.NFA an-na-mu-che (unspecified) vs. an-ni-mu-che (unspecified)

  c)  variation between 1PLI suffix -mi and -me: According to one of the younger consultants, -mi is the unspecified form, and -me is used by some speakers and is probably borrowed from other Kom varieties. This is confirmed by another speaker. So, we have tagged -me as a "dialect variant".

  * 1PLI.NFA
ka-se-mi	(unspecified)
ka-se-me	(dialect)
  * 1PLI.NFN
se-mak-me	(unspecified)
se-mak-mi	(dialect)
  * 1PLI.FA
ka-se-ang-mi	(formal)
ka-se-ang-me	(dialect)
  * 1PLI.FN
se-ang-mak-mi	(formal)
se-ang-mak-me	(dialect)

  d) variation between in- and an- for 3PL prefix in future and non-future affirmative paradigms: According to one of the older consultant, an- is the correct form. However, the other consultants do not corroborate this claim, as they use both forms interchangeably. So, we have tagged them as "unspecified".

  * 3PL-3PL.NFA
in-mu-ai	(unspecified)
an-mu-ai	(unspecified)
  * 3PL-1PLE.NFA
in-na-mu-ung	(unspecified)
an-na-mu-ung	(unspecified)
  * 3PL-2PL.FA
in-na-mu-ang-chui	(formal)
an-na-mu-ang-chui	(formal)
  * 3PL-1SG.FA
in-na-mu-ang	(formal)
an-na-mu-ang	(formal)

  e) optional SAP\_O: One of the older speaker often constructs forms without the SAP\_O marker na-/ni- in future and non-future affirmative paradigms. The other speakers also deemed these forms as accpetable. So, we have tagged the variant form as "optional\_sap\_o".

  * 3PL-2PL.FA an-na-mu-ang-chui (unspecified) vs. an-mu-ang-chui (optional\_sap\_o)
  * 1PLE-2SG.NFA kan-na-mu-che (unspecified) vs. kan-mu-che (optional\_sap\_o)



N.B: Some idiosyncratic variation is also noted in the speech of the same older speaker mentioned above. He oftern constructs forms that are different from other consultants such as variable order, optional plural, dialect variation, and optional object marker, see examples given below. For instance, he sometimes constructs forms without the third person plural marker "hei" in 3>3PL future and non-future affirmative paradigm. This construction is possible and observed in other Kom varieties in an informal context. However, the other consultants of Nunthangtampak consider this construction ungrammatical. That is why we have removed it from the data set. Likewise, other variant forms that are not entirely (or partially) accepted/attested by other consultants are not included in this data set. Neverthess, all these variant forms present an interesting case study for language change and variation.

* 3PL-1PLE.FN
na-mu-ang-mak-ai (formal)
na-mu-mak-ang-ai (variable\_order)
* 3PL-2SG.FN
na-mu-ang-mak-ai (formal)
na-mu-mak-ang-ai (variable\_order)
* 1SG-2PL.NFN
na-mu-mak-ang-chui (formal)
mu-mak-chui-ang (variable\_order, optional\_sap\_o)
* 3PL-3PL.NFA
an-mu-ai (unspecified)
an-mu (optional\_plural)
* 3SG-3PL.FA
a-mu-ang-ai (unspecified)
a-mu-ang (optional\_plural)
* 2PL-3SG.FN
mung-mak-chui (informal)
mung-mak-chei	(dialect\_var)
* 1SG-3PL.NFN
mu-mang-ai	(informal)
mu-ming-ai	(dialect\_var)
* 1PLE-2PL.NFA
kan-ni-mu-chui	(unspecified)
kan-ni-mu	(optional subject marker)
* 3PL-1PLE.NFA
an-ni-mu-ung	(formal)
an-ni-mu	(optional subject marker)



## References

Aimol, Chongom Damrengthang. 2007. A Descriptive Grammar of Kom. PhD thesis. Canchipur: Manipur University.

Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. “A Database of Person Marking in South-Central Trans-Himalayan”. *Journal of Open Humanities Data* 12 (1): 58. [https://doi.org/10.5334/johd.505](https://doi.org/10.5334/johd.505).

Kom, Karung Tarun. 2009. A Description of the Kom speech with special emphasis on variation. PhD thesis. Shillong: North-Eastern Hill University.