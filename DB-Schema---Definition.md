# Update (0.0.6)
Following is the **Specification**, as in those of RFC or Web Standards. This implies that this document may not carry every detail of plan in the actual implementation. Concept and part of the actual implementation plan both exist in the document.

### Notations on properties
-  default: mandatory field 
- *: 0 or more
- +: 1 or more
- (): may not be present in the properties of actual implementation. Exists as logical concept.

### Thoughts on key `label`
Use of the term `label` in RDF has influenced the decision to use in Marmoym. Advised by @jcooky.
- Data may be represented using such keys as `label@EN`, `label@KO` later on.

# Core Space of Marmoym
## Term
- Entry in the dictionary. This has to be unique. Also could be named as _word_. 고유한 사전의 표제어
- Two different `term`s can never have the same label (value).
  > If a.termId != b.termId,
  > then a.label != b.label
- `label` is the character representation of the term. This may contain control characters such as '\n'
- `roman` is a romanized representation of the value of Term.
- `term` may be _tagged_ with another `term`. See description below for `tag`.

### Examples
```
{id: 0, label: '실화니', roman: 'sirhoani'}
``` 

### Properties
- id
- label
- roman
- (`Definition`+)
- (`Tag`*)

## Definition
- The **most important** unit, and one of the entities of Marmoym.
- `Definition` has a number of properties the information of which are listed below.
- A single `definition` can be linked to one or more `term`s. Similarly, a `term` can be linked to one or more `definition`s.

### Examples
```
{id: 0, label: '대상이 사실이냐는 의문의 표현이다', ...}
```

### Properties
- id
- label
- (`Term`+)
- (`POS`*)
- (`Usage`+)
- (`GraphicDescription`*)
- (`Origin`*)

## Tag
- `Tag` is the relation between two different `term`s.
- A `term` can have zero or more related `term`s. Note that a record of `tag` always has two different `term`s.
- `Degree` shows how closely related the two terms are.
- `termRltdLabel` exists in case there is no record already written in `Term`

### Examples
```
{id: 0, termId: 0, termRltdId: '2', termRltdLabel: '아프리카방송' degree: 51} // 실화니? <=> 아프리카 방송
{id: 1, termId: 0, termRltdId: '3', termRltdLabel: '신조어' degree: 24} // 실화니? <=> 신조어
```

### Properties
- id
- termId
- termRltdLabel
- termRltdId
- degree
- (`Term`)
- (`Term`+)

## POS
- Part of speech, 품사
- A `pos` can have be linked to several `definition`s. A `definition` can have one or more `pos`'.

### Examples
```
{id: 0, label: '의문문', labelEn: 'Interogative phrase'}
```

### Properties
- id
- label
- labelEn

## Usage
- How the expression is used in the actual speech, 용례.
- A `usage` can be linked to a single `definition`. A `definition` may have one or more `usage`s.

### Examples
```
{id: 0, label: '민구 차 산거 실화니?' defId: 0}
```

### Properties
- id
- label
- defId
- (`Definition`)

## GraphicDescription
- Address of images, videos or any type of multimedia content that can help explain the concept of the term. 이미지 혹은 영상 (의 웹 주소).
- A `graphicDescription` can be linked to a single `definition`. A `definition` may have zero or more `graphicDescription`s.

### Examples
```
{
  id: 0, 
  url: 'https://namu.wiki/w/%ED%8C%8C%EC%9D%BC:external/tvchosun.com/2016100414283934541555782740949.png', 
  defId: 0
}
```

### Properties
- id
- url
- defId

## Origin
- Origin of the expression. 표현이 발생한 근원
- An `origin` can be linked to one or more `definition`. A `definition` may have zero or more `origin`s.

### Examples
```
{id: 0, label: '한국 아프리카 방송의 bj철구가 처음 사용하였다. (2016.08)', defId: 0}
```

### Properties
- id
- label
- defId+
- `Definition+`

## Reference
- Refers to the source of information. This source could have helped define the term.
- A `reference` can be linked to a single `definition`. A `definition` may have zero or more `reference`s.

### Examples 
```
{id: 0, url: 'https://namu.wiki/w/실화', defId: 0}
```

### Properties
- id
- url
- defId
- `Definition`