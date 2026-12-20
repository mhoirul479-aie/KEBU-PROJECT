# KEBU - Tutor UT (AI Tutor Agent)

**KEBU - Tutor UT** adalah prototipe *AI Agent* berbasis *low-code workflow* (Langflow) yang dirancang untuk membantu mahasiswa Universitas Terbuka (khususnya program studi Sistem Informasi) dalam memahami materi kuliah berdasarkan dokumen/modul yang diunggah.

## Tujuan Proyek
Proyek ini dibuat sebagai **submission Capstone Project** untuk program **Hacktiv8 x IBM**. Tujuan utamanya adalah mengimplementasikan arsitektur *AI Agent* dasar yang mampu berperan sebagai tutor virtual interaktif dengan *grounding* pada file materi referensi yang diberikan oleh pengguna.

## Arsitektur & Alur Kerja (Flow)
Sistem dibangun menggunakan **Langflow** dengan alur kerja dasar (*basic agentic flow*):

![Alur Kerja KEBU Tutor UT](assets/Workflow%20KEBU%20-%20Tutor%20SI%20UT.png)

```text
[Prompt Template] ──► (Agent Instructions) ─┐
[Read File]       ──► (Tools / Raw Content) ├──► [Agent (gemini-3.8-flash)] ──► [Chat Output]
[Chat Input]      ──► (User Input)         ─┘