Backup


# Update (0.0.4)
Following is the **Specification**, as in those of RFC or Web Standards. This implies that this document may not carry every detail of plan in the actual implementation. 

### Notations
-  default: mandatory field 
- *: 0 or more
- +: 1 or more

### Thoughts on key `label`
Use of the term `label` in RDF has influenced the decision to use in Marmoym. Advised by @jcooky 

# Space of Marmoym
## Term
- Entry in the dictionary. This has to be unique. Also could be named as _word_. 고유한 사전의 표제어
- Two different `term`s can never have the same label (value).
  > If a.termId != b.termId,
  > then a.label != b.label
- `label` is the character representation of the term. This may contain control characters such as '\n'
- `roman` is a romanized representation of the value of Term.
- `tag` See description below.

### Examples
- {id: 0, label: '실화니', roman: 'sirhoani', ...}

### Properties
- id
- label
- roman
- tag*

## Definition
- The **most important** unit, and one of the entities of Marmoym.
- `Definition` has a number of properties the information of which are listed below.

### Examples
- {id: 0, label: '대상이 사실이냐는 의문의 표현이다', ...}

### Properties
- id
- label
- pos*
- usage+
- img*
- origin*

## Tag
- `Tag` is a word (term) that is semantically related to the given `term`. Note that `tag` itself may be `term`.
- A `tag` can be linked to several `term`s. A `term` can have zero or more `tag`s, as well.

### Examples
- {id: 0, label: '인터넷 용어, 아프리카 방송, 신조어'}

### Properties
- id
- label

## POS
- Part of speech, 품사
- A `pos` can have be linked to several `definition`s. A `definition` can have one or more `pos`'.

### Examples
- {id: 0, label: '의문문', labelEn: 'Interogative phrase'}

### Properties
- id
- label
- labelEn

## Usage
- How the expression is used in the actual speech, 용례.
- A `usage` can be linked to a single `definition`. A `definition` may have one or more `usage`s.

### Examples
- {id: 0, label: '민구 차 산거 실화니?' defId: 0}

### Properties
- id
- label
- defId

## GraphicDescription
- Address of images, videos or any type of multimedia content that can help explain the concept of the term. 이미지 혹은 영상 (의 웹 주소).
- A `graphicDescription` can be linked to a single `definition`. A `definition` may have zero or more `graphicDescription`s.

### Examples
- {id: 0, url: 'https://namu.wiki/w/%ED%8C%8C%EC%9D%BC:external/tvchosun.com/2016100414283934541555782740949.png', defId: 0}

### Properties
- id
- url
- defId

## Origin
- Origin of the expression. 표현이 발생한 근원
- An `origin` can be linked to a single `definition`. A `definition` may have zero or more `origin`s.

### Examples
- {id: 0, label: '한국 아프리카 방송의 bj철구가 처음 사용하였다. (2016.08)', defId: 0}

### Properties
- id
- label
- defId

## Reference
- Refers to the source of information. This source could have helped define the term.
- A `reference` can be linked to a single `definition`. A `definition` may have zero or more `reference`s.

### Examples 
- {id: 0, url: 'https://namu.wiki/w/실화', defId: 0}

### Properties
- id
- url
- defId