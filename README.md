---
license: Apache License 2.0
tags:
- 电子病历
- 住院病例
- 结构化文本
- 脱敏数据
- 医疗NLP
- 信息抽取
- clinical-records
- de-identified
configs:
- config_name: default
  data_files:
  - split: train
    path: data/cases.jsonl
---

# 脱敏住院病例结构化样本 3 例

妇产科、心外科、心内科各 1 例。年龄以区间表示，病历按记录段落组织。

[逐文件下载](https://github.com/lengfeng650-star/deidentified-inpatient-records-sample-3/blob/main/meta/downloads.md)

## 数据构成

[病例数据](https://raw.githubusercontent.com/lengfeng650-star/deidentified-inpatient-records-sample-3/main/data/cases.jsonl) 每行一例。[病例索引](https://raw.githubusercontent.com/lengfeng650-star/deidentified-inpatient-records-sample-3/main/metadata/case_manifest.jsonl) 汇总每例的诊断和段落数量。

## 字段清单

| 对象 | 字段 |
| --- | --- |
| 病例基本信息 | `case_id`、`record_type`、`deidentification_status`、`sex`、`age_group`、`department` |
| 病历内容 | `diagnosis_summary`、`record_sections` |
| 索引补充字段 | `diagnosis_count`、`section_count`、`json_chars`、`sha256` |

## 适用场景

电子病历分段、诊断和临床信息抽取、文本检索及评测。

## 许可与署名

数据集许可为 Apache License 2.0。禁止尝试识别病例中的个人。

## 联系方式

[数巨有谱官网](https://www.shujuyoupu.com/) · [bussiness@shujuyoupu.com](mailto:bussiness@shujuyoupu.com)
