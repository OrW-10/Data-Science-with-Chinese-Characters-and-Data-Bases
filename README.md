Chinese Characters and Radicals Analysis

Team members info: Or Waingortin, Hadas Grossztein, Eliana Haddad

Problem description:
In the Chinese language, words are made up of radicals (sub-pictures) rather than letters. Each of these radicals also contains an assigned meaning by themselves which could give interesting insights into the language. In addition, the Chinese characters have been simplified in mainland China, and kept traditional in some places.
We wanted to build a database using the Chinese radicals and the words they make up to gain new insight on the Chinese language. We intend: to try and see if we can predict if a character is in Traditional or Simplified form based on different features; to try and see if there’s a correlation between character structures and their meanings; and to try and gain concrete insight into what are the most influential radicals and components (structurally speaking).

Data:
In this project, we used multiple datasets to gather detailed information on Chinese characters. The most comprehensive dataset was the Unihan Database, which contains about 98,000 Chinese, Japanese, and Korean characters. We used only the Chinese characters and radicals. The data, totaling ~40MB, is stored in TXT files with tab-separated lines.
The Unihan files we used were:
● RSIndex.txt: contains all radicals and their corresponding characters according to the radical dictionary categorization1, sorted by radical number and additional strokes. We used it to identify the 50 most common radicals and the characters containing them to build our dataset.
● Unihan_Variants.txt: contains character variants in the format [character Unicode, variant type, variant Unicode]. We used kSimplifiedVariant and kTraditionalVariant to classify our characters as Traditional or Simplified or Both2, though it did not cover all characters.
● Unihan_Readings.txt: provides writing forms, pronunciation, and meanings (kDefinition) for each character. We used it to get the meanings for our characters.
● Unihan_IRGSources.txt: contains each character’s source, dictionary radical (kRSUnicode,radical ID), and stroke count (kTotalStrokes). We used it to get the dictionary radical and stroke count. Dictionary radicals with an apostrophe (') are simplified. Without it, they are traditional. The number format encodes the radical number and additional strokes.
Since Unihan lacked full categorization, we also used TSCharacters.txt and STCharacters.txt (~34KB each) containing simplified variants of traditional characters and traditional variants of simplified characters (overall ~4000 characters). Even after this, some characters remained 2 Some Chinese characters are used in both writing systems.
1 Each Chinese character is associated with ~one radical in the dictionary.
uncategorized, so we scraped Wiktionary, saving results in wiktionary_cache.csv (in the format [char,category], 47KB). Only a small number of characters remained uncategorized after scraping.
For radical decomposition, as no online dataset was fully reliable, we scraped hanzicraft and saved the results in decomposition_scraping.csv (in the format [char,decomposition], 360KB), with manual corrections as needed. For component decomposition, we used wikimedia_decomposition.csv (730KB) that we copied from Wikimedia, covering ~21,000 characters decomposed into two or three components each.
Radicals_after_merge.csv (sources: yellowbridge and archchinese) - used as reference and for radical meanings in top_k nodes bargraph.

Our solution:
Category prediction: We investigate whether a Chinese character’s category (Traditional / Simplified / Both) can be predicted from its features. We trained a Decision Tree and Random Forest models only on characters with known categorization (excluding “Unknown”). For each character we used the features: the stroke count (total_strokes), a binary indicator of whether the dictionary radical is simplified or traditional (is_simplified_radical), one-hot encoded binary columns for each radical in the character (using all_radicals), and the character’s categorization in the dataset (Simplified / Traditional / Both). We split the data into 70%/30% training/test sets (after evaluating several options). We tuned the models using GridSearchCV to optimize f1_macro for balanced performance across categories, and ensured reproducibility with a fixed random_state.


Brief Conclusion:
We built models that successfully predicted the category of characters, categorized characters into communities and revealed modest correlations between character structures and their semantic meanings, and provided an in-depth analysis of the most frequently used components.
