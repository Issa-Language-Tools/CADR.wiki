# Arabic Word Forms

TBD. List all the word forms in Arabic and the different fields we'll need to describe it in the db. 

## General Format:

Every entry will have the following
- unique row id (INT)
- root: triliteral or quadriliteral root (E.g. **ف - ع - ل**)
- grammatical category: (e.g. Noun, Verb, Masdar, PP (Passive Particle), AP (Active Participle), etc.)
- word form: if it's a verb, Form I, Form V, Form IV, if it's a noun: Singulative, Collective, Abstract
- <?>: For verb forms II it can take a couple different meanings either being causative or intensive. Some verb forms are not derived and do not take on the same meaning as other words of that form.
- Dialect: If we have words that are uniquely identifiable to a certain dialect within Levantine, note it here.
- Etymology: Origin of the word (say if it's borrowed from English, or Turkish etc.).

Optimization for the db:
- root will be stored in a separate table and associated with a root_id.
Arabic text is more complex to store and search than raw integers so for searching purposes it will be faster to associate every root with a unique integer and search that integer. This means every row will actually store a "root_id" field as opposed to a literal root, but on the frontend a join operation will happen to fetch the actual root when we display the information to the end user.

- Relations table built to describe the relationship of different words to each other
Words are derivable by many other words beyond simply sharing a root, this relationship will be described in a separate table. We will use the unique row id to in place reference what word is derived by another word. For example, حفار is derivable from حفر and then حفارة is derived from حفار. These mappings will be stored separately to the dictionary table.