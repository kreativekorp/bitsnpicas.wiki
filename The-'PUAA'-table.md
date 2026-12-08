## General table information

The _Private Use Area attribute table_ (tag name: `'PUAA'`) provides a method for specifying Unicode character properties for characters in the Unicode Private Use Area (code points `E000-F8FF`, `F0000-FFFFD`, and `100000-10FFFD`).

**This table is not part of the Unicode Standard and is not endorsed by the Unicode Consortium. The information included in this table should be considered informative only and is not expected to be used by any text rendering engine.**

## PUA Attribute Table Format

The table header gives the table version number, the number of properties defined, and the offset in bytes to the property name and subtable. The format of the table header is as follows:

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `version` | The table version number. Set to 1. |
| `UInt16` | `propertyCount` | The number of properties defined. |
| `PropertyRecord` | `propertyRecord[propertyCount]` | The property records array. |

The property records array follows the table header. Each record consists of an offset to the property name and an offset to the subtable header. Here is the format of a `PropertyRecord`:

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt32` | `propertyNameOffset` | Offset in bytes from the start of the table to the property name. |
| `UInt32` | `subtableHeaderOffset` | Offset in bytes from the start of the table to the subtable header. |

Property records should be sorted in ascending order by property name. The property name consists of a length byte followed by the name in UTF-8.

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt8` | `length` | Length of string in bytes. |
| `UInt8` | `name[length]` | UTF-8 encoded string. |

## Property Subtable Format

Each property record points to a property subtable header consisting of the number of entries and an array of entry records. The format of the subtable header is as follows:

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `entryCount` | The number of entries in this subtable. |
| `EntryRecord` | `entryRecord[entryCount]` | The entry records array. |

The entry records array follows the subtable header. Each record consists of a type, a range of code points, and a value or offset.

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt8` | `entryType` | The type of the entry data. |
| `UInt8` | `plane` | The Unicode plane of the range of code points covered by this entry. One of 0, 15, or 16. |
| `UInt16` | `firstCodePoint` | The least significant 16 bits of the first code point covered by this entry. |
| `UInt16` | `lastCodePoint` | The least significant 16 bits of the last code point covered by this entry. |
| `UInt32` | `entryData` | Interpretation varies according to `entryType`. |

The `entryType` field determines the interpretation of the `entryData` field:

| Entry Type ID | Entry Type | Meaning |
| ---- | ---- | ---- |
| `1` | `Single` | The `entryData` field contains either an offset to a UTF-8 character string or a 0-4 byte ASCII character string. |
| `2` | `Multiple` | The `entryData` field contains an offset to an array of `Single` values, one for each code point. |
| `3` | `Boolean` | The `entryData` field contains zero for a `false` property value or nonzero for a `true` property value. |
| `4` | `Decimal` | The `entryData` field contains a plain integer value. |
| `5` | `Hexadecimal` | The `entryData` field contains a Unicode code point value. |
| `6` | `HexMultiple` | The `entryData` field contains an offset to an array of `Hexadecimal` values, one for each code point. |
| `7` | `HexSequence` | The `entryData` field contains an offset to an array of Unicode code point values. |
| `8` | `CaseMapping` | The `entryData` field contains an offset to an array of Unicode code point values, plus a `Single` value. |
| `9` | `NameAlias` | The `entryData` field contains an offset to an array of two `Single` values, one for a name and one for a name type. |

### Entry Type 1 (`Single`)

If the most significant bit of the `entryData` field is clear, the `entryData` field contains an offset in bytes from the start of the table to a property value string. The property value string consists of a length byte followed by the value in UTF-8.

If the most significant bit of the `entryData` field is set, the `entryData` field itself contains up to four ASCII characters, padded with null bytes if less than four. For example, `CC61746E` is the string `"Latn"`, `CC750000` is the string `"Lu"`, and `80000000` is the empty string `""`.

The value of the entry applies to the entire range of code points. If multiple entries of type 1 or 2 apply to a code point, the value of the property for that code point shall be the concatenation of all values of matching entries, in the order in which they are encountered. It is possible for the resulting property value to exceed 255 bytes.

### Entry Type 2 (`Multiple`)

The `entryData` field contains an offset in bytes from the start of the table to an array of values. The array starts with the number of values, which should equal the number of code points covered by the entry:

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `valueCount` | The number of values. Should equal `lastCodePoint - firstCodePoint + 1`. |
| `UInt32` | `valueData[valueCount]` | The array of values, each interpreted as in entry type 1. |

The first value applies to `firstCodePoint`, the second to `firstCodePoint + 1`, and so on. Each `valueData` field contains either an offset to a string, or up to four ASCII characters with the most significant bit set, as in entry type 1. If multiple entries of type 1 or 2 apply to a code point, the value of the property for that code point shall be the concatenation of all values of matching entries, in the order in which they are encountered. It is possible for the resulting property value to exceed 255 bytes.

### Entry Type 3 (`Boolean`)

The `entryData` field contains a boolean value. If zero, the property value is false. If nonzero, the property value is true. The value of the entry applies to the entire range of code points.

This entry type is used for boolean properties such as `Bidi_Mirrored` from `UnicodeData.txt`, `White_Space` from `PropList.txt`, or `Emoji_Component` from `emoji-data.txt`.

### Entry Type 4 (`Decimal`)

The `entryData` field contains a decimal integer value. The value of the entry applies to the entire range of code points.

This entry type is used for `Canonical_Combining_Class` from `UnicodeData.txt` as well as some Unihan properties such as `kTotalStrokes`.

### Entry Type 5 (`Hexadecimal`)

The `entryData` field contains a single code point value. The value of the entry applies to the entire range of code points.

This entry type is used for properties such as `Bidi_Mirroring_Glyph` and `Simple_Uppercase_Mapping`.

### Entry Type 6 (`HexMultiple`)

The `entryData` field contains an offset in bytes from the start of the table to an array of code point values. The array starts with the number of code point values, which should equal the number of code points covered by the entry:

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `valueCount` | The number of values. Should equal `lastCodePoint - firstCodePoint + 1`. |
| `UInt32` | `valueData[valueCount]` | The array of values, each interpreted as in entry type 5. |

The first code point value applies to `firstCodePoint`, the second to `firstCodePoint + 1`, and so on. Each `valueData` field contains a single code point value, as in entry type 5.

This entry type is used for properties such as `Bidi_Mirroring_Glyph` and `Simple_Uppercase_Mapping`.

### Entry Type 7 (`HexSequence`)

The `entryData` field contains an offset in bytes from the start of the table to an array. The array contains any number of code point values, interpreted as in entry type 5.

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `valueCount` | The number of code point values. |
| `UInt32` | `valueData[valueCount]` | The array of code point values. |

The array itself is the value of the entry, which applies to the entire range of code points.

This entry type is used for the `Decomposition_Mapping` property from `UnicodeData.txt`.

### Entry Type 8 (`CaseMapping`)

The `entryData` field contains an offset in bytes from the start of the table to an array. The array contains any number of code point values, interpreted as in entry type 5, followed by one string value, interpreted as in entry type 1.

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `valueCount` | The number of values: the number of code points, plus 1. |
| `UInt32` | `mappingValueData[valueCount-1]` | The array of code point values. |
| `UInt32` | `conditionValueData` | The status or condition value, interpreted as in entry type 1. |

The array itself is the value of the entry, which applies to the entire range of code points.

This entry type is used for the `Case_Folding` property from `CaseFolding.txt` and the special casing properties from `SpecialCasing.txt`.

### Entry Type 9 (`NameAlias`)

The `entryData` field contains an offset in bytes from the start of the table to an array. The array contains two string values, interpreted as in entry type 1.

| Type | Name | Description |
| ---- | ---- | ---- |
| `UInt16` | `valueCount` | The number of values. Must equal 2. |
| `UInt32` | `aliasValueData` | The alias value, interpreted as in entry type 1. |
| `UInt32` | `typeValueData` | The type value, interpreted as in entry type 1. |

The array itself is the value of the entry, which applies to the entire range of code points.

This entry type is used for the `Name_Alias` property from `NameAliases.txt`.

## Property Names

| Property                              | Source File                           | Entry Type (Typical)                                  |
| ------------------------------------- | ------------------------------------- | ----------------------------------------------------- |
| `Age`                                 | `DerivedAge.txt`                      | `Single`, `Multiple`                                  |
| `ASCII_Hex_Digit`                     | `PropList.txt`                        | `Boolean`                                             |
| `Bidi_Class`                          | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Bidi_Control`                        | `PropList.txt`                        | `Boolean`                                             |
| `Bidi_Mirrored`                       | `UnicodeData.txt`                     | `Boolean`                                             |
| `Bidi_Mirroring_Glyph`                | `BidiMirroring.txt`                   | `Hexadecimal`, `HexMultiple`                          |
| `Bidi_Paired_Bracket`                 | `BidiBrackets.txt`                    | `Hexadecimal`, `HexMultiple`                          |
| `Bidi_Paired_Bracket_Type`            | `BidiBrackets.txt`                    | `Single`, `Multiple`                                  |
| `Block`                               | `Blocks.txt`                          | `Single`                                              |
| `Canonical_Combining_Class`           | `UnicodeData.txt`                     | `Decimal`                                             |
| `Case_Folding`                        | `CaseFolding.txt`                     | `CaseMapping`                                         |
| `Composition_Exclusion`               | `CompositionExclusions.txt`           | `Boolean`                                             |
| `Dash`                                | `PropList.txt`                        | `Boolean`                                             |
| `Decomposition_Mapping`               | `UnicodeData.txt`                     | `HexSequence`                                         |
| `Decomposition_Type`                  | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Deprecated`                          | `PropList.txt`                        | `Boolean`                                             |
| `Diacritic`                           | `PropList.txt`                        | `Boolean`                                             |
| `East_Asian_Width`                    | `EastAsianWidth.txt`                  | `Single`, `Multiple`                                  |
| `Emoji`                               | `emoji-data.txt`                      | `Boolean`                                             |
| `Emoji_Component`                     | `emoji-data.txt`                      | `Boolean`                                             |
| `Emoji_Modifier`                      | `emoji-data.txt`                      | `Boolean`                                             |
| `Emoji_Modifier_Base`                 | `emoji-data.txt`                      | `Boolean`                                             |
| `Emoji_Presentation`                  | `emoji-data.txt`                      | `Boolean`                                             |
| `Equivalent_Unified_Ideograph`        | `EquivalentUnifiedIdeograph.txt`      | `Hexadecimal`, `HexMultiple`                          |
| `Extended_Pictographic`               | `emoji-data.txt`                      | `Boolean`                                             |
| `Extender`                            | `PropList.txt`                        | `Boolean`                                             |
| `General_Category`                    | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Grapheme_Cluster_Break`              | `GraphemeBreakProperty.txt`           | `Single`, `Multiple`                                  |
| `Hangul_Syllable_Type`                | `HangulSyllableType.txt`              | `Single`, `Multiple`                                  |
| `Hex_Digit`                           | `PropList.txt`                        | `Boolean`                                             |
| `Hyphen`                              | `PropList.txt`                        | `Boolean`                                             |
| `ID_Compat_Math_Continue`             | `PropList.txt`                        | `Boolean`                                             |
| `ID_Compat_Math_Start`                | `PropList.txt`                        | `Boolean`                                             |
| `Ideographic`                         | `PropList.txt`                        | `Boolean`                                             |
| `IDS_Binary_Operator`                 | `PropList.txt`                        | `Boolean`                                             |
| `IDS_Trinary_Operator`                | `PropList.txt`                        | `Boolean`                                             |
| `IDS_Unary_Operator`                  | `PropList.txt`                        | `Boolean`                                             |
| `Indic_Positional_Category`           | `IndicPositionalCategory.txt`         | `Single`, `Multiple`                                  |
| `Indic_Syllabic_Category`             | `IndicSyllabicCategory.txt`           | `Single`, `Multiple`                                  |
| `ISO_Comment`                         | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Jamo_Short_Name`                     | `Jamo.txt`                            | `Single`                                              |
| `Join_Control`                        | `PropList.txt`                        | `Boolean`                                             |
| `Joining_Group`                       | `ArabicShaping.txt`                   | `Single`, `Multiple`                                  |
| `Joining_Type`                        | `ArabicShaping.txt`                   | `Single`, `Multiple`                                  |
| `Line_Break`                          | `LineBreak.txt`                       | `Single`, `Multiple`                                  |
| `Logical_Order_Exception`             | `PropList.txt`                        | `Boolean`                                             |
| `Lowercase_Mapping`                   | `SpecialCasing.txt`                   | `CaseMapping`                                         |
| `Name`                                | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Name_Alias`                          | `NameAliases.txt`                     | `NameAlias`                                           |
| `Noncharacter_Code_Point`             | `PropList.txt`                        | `Boolean`                                             |
| `Numeric_Type`                        | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Numeric_Value`                       | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Other_Alphabetic`                    | `PropList.txt`                        | `Boolean`                                             |
| `Other_Default_Ignorable_Code_Point`  | `PropList.txt`                        | `Boolean`                                             |
| `Other_Grapheme_Extend`               | `PropList.txt`                        | `Boolean`                                             |
| `Other_ID_Continue`                   | `PropList.txt`                        | `Boolean`                                             |
| `Other_ID_Start`                      | `PropList.txt`                        | `Boolean`                                             |
| `Other_Lowercase`                     | `PropList.txt`                        | `Boolean`                                             |
| `Other_Math`                          | `PropList.txt`                        | `Boolean`                                             |
| `Other_Uppercase`                     | `PropList.txt`                        | `Boolean`                                             |
| `Pattern_Syntax`                      | `PropList.txt`                        | `Boolean`                                             |
| `Pattern_White_Space`                 | `PropList.txt`                        | `Boolean`                                             |
| `Prepended_Concatenation_Mark`        | `PropList.txt`                        | `Boolean`                                             |
| `Quotation_Mark`                      | `PropList.txt`                        | `Boolean`                                             |
| `Radical`                             | `PropList.txt`                        | `Boolean`                                             |
| `Regional_Indicator`                  | `PropList.txt`                        | `Boolean`                                             |
| `Script`                              | `Scripts.txt`                         | `Single`, `Multiple`                                  |
| `Script_Extensions`                   | `ScriptExtensions.txt`                | `Single`, `Multiple`                                  |
| `Sentence_Break`                      | `SentenceBreakProperty.txt`           | `Single`, `Multiple`                                  |
| `Sentence_Terminal`                   | `PropList.txt`                        | `Boolean`                                             |
| `Simple_Lowercase_Mapping`            | `UnicodeData.txt`                     | `Hexadecimal`, `HexMultiple`                          |
| `Simple_Titlecase_Mapping`            | `UnicodeData.txt`                     | `Hexadecimal`, `HexMultiple`                          |
| `Simple_Uppercase_Mapping`            | `UnicodeData.txt`                     | `Hexadecimal`, `HexMultiple`                          |
| `Soft_Dotted`                         | `PropList.txt`                        | `Boolean`                                             |
| `Terminal_Punctuation`                | `PropList.txt`                        | `Boolean`                                             |
| `Titlecase_Mapping`                   | `SpecialCasing.txt`                   | `CaseMapping`                                         |
| `Unicode_1_Name`                      | `UnicodeData.txt`                     | `Single`, `Multiple`                                  |
| `Unified_Ideograph`                   | `PropList.txt`                        | `Boolean`                                             |
| `Uppercase_Mapping`                   | `SpecialCasing.txt`                   | `CaseMapping`                                         |
| `Variation_Selector`                  | `PropList.txt`                        | `Boolean`                                             |
| `Vertical_Orientation`                | `VerticalOrientation.txt`             | `Single`, `Multiple`                                  |
| `White_Space`                         | `PropList.txt`                        | `Boolean`                                             |
| `Word_Break`                          | `WordBreakProperty.txt`               | `Single`, `Multiple`                                  |
| `kAccountingNumeric`                  | `Unihan_NumericValues.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kAlternateTotalStrokes`              | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kBigFive`                            | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kCangjie`                            | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kCantonese`                          | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kCCCII`                              | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kCheungBauer`                        | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kCheungBauerIndex`                   | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kCihaiT`                             | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kCNS1986`                            | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kCNS1992`                            | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kCompatibilityVariant`               | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kCowles`                             | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kDaeJaweon`                          | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kDefinition`                         | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kEACC`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kFanqie`                             | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kFenn`                               | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kFennIndex`                          | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kFourCornerCode`                     | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kFrequency`                          | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kGB0`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kGB1`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kGB3`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kGB5`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kGB7`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kGB8`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kGradeLevel`                         | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kGSR`                                | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kHangul`                             | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kHanYu`                              | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kHanyuPinlu`                         | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kHanyuPinyin`                        | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kHDZRadBreak`                        | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kHKGlyph`                            | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kHKSCS`                              | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kIBMJapan`                           | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kIICore`                             | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_GSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_HSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_JSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_KPSource`                       | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_KSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_MSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_SSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_TSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_UKSource`                       | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_USource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRG_VSource`                        | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kIRGDaeJaweon`                       | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kIRGDaiKanwaZiten`                   | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kIRGHanyuDaZidian`                   | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kIRGKangXi`                          | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kJa`                                 | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kJapanese`                           | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kJapaneseKun`                        | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kJapaneseNewVariant`                 | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kJapaneseOldVariant`                 | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kJapaneseOn`                         | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kJinmeiyoKanji`                      | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kJis0`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kJIS0213`                            | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kJis1`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kJoyoKanji`                          | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kKangXi`                             | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kKarlgren`                           | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kKorean`                             | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kKoreanEducationHanja`               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kKoreanName`                         | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kKPS0`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kKPS1`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kKSC0`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kKSC1`                               | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kLau`                                | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kMainlandTelegraph`                  | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kMandarin`                           | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kMatthews`                           | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kMeyerWempe`                         | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kMojiJoho`                           | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kMorohashi`                          | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kNelson`                             | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kOtherNumeric`                       | `Unihan_NumericValues.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kPhonetic`                           | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kPrimaryNumeric`                     | `Unihan_NumericValues.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kPseudoGB1`                          | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kReading`                            | `NushuSources.txt`                    | `Single`, `Multiple`                                  |
| `kRSAdobe_Japan1_6`                   | `Unihan_RadicalStrokeCounts.txt`      | `Single`, `Multiple`                                  |
| `kRSJapanese`                         | `Unihan_RadicalStrokeCounts.txt`      | `Single`, `Multiple`                                  |
| `kRSKangXi`                           | `Unihan_RadicalStrokeCounts.txt`      | `Single`, `Multiple`                                  |
| `kRSKanWa`                            | `Unihan_RadicalStrokeCounts.txt`      | `Single`, `Multiple`                                  |
| `kRSKorean`                           | `Unihan_RadicalStrokeCounts.txt`      | `Single`, `Multiple`                                  |
| `kRSTUnicode`                         | `TangutSources.txt`                   | `Single`, `Multiple`                                  |
| `kRSUnicode`                          | `Unihan_IRGSources.txt`               | `Single`, `Multiple`                                  |
| `kSBGY`                               | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kSemanticVariant`                    | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kSimplifiedVariant`                  | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kSMSZD2003Index`                     | `Unihan_DictionaryIndices.txt`        | `Single`, `Multiple`                                  |
| `kSMSZD2003Readings`                  | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kSpecializedSemanticVariant`         | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kSpoofingVariant`                    | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kSrc_NushuDuben`                     | `NushuSources.txt`                    | `Single`, `Multiple`                                  |
| `kStrange`                            | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kTaiwanTelegraph`                    | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kTang`                               | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kTayNumeric`                         | `Unihan_NumericValues.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kTGH`                                | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kTGHZ2013`                           | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kTGT_MergedSrc`                      | `TangutSources.txt`                   | `Single`, `Multiple`                                  |
| `kTotalStrokes`                       | `Unihan_IRGSources.txt`               | `Decimal`                                             |
| `kTraditionalVariant`                 | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
| `kUnihanCore2020`                     | `Unihan_DictionaryLikeData.txt`       | `Single`, `Multiple`                                  |
| `kVietnamese`                         | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kVietnameseNumeric`                  | `Unihan_NumericValues.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kXerox`                              | `Unihan_OtherMappings.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kXHC1983`                            | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kZhuang`                             | `Unihan_Readings.txt`                 | `Single`, `Multiple`                                  |
| `kZhuangNumeric`                      | `Unihan_NumericValues.txt`            | `Decimal`, `Single`, `Multiple`                       |
| `kZVariant`                           | `Unihan_Variants.txt`                 | `Hexadecimal`, `HexMultiple`, `Single`, `Multiple`    |
