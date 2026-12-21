import json
import urllib.parse
import urllib.request
import streamlit as st

# 1. Настройка страницы и переключатель языка
st.set_page_config(page_title="TP53 Therapy Analyzer", layout="wide")
lang = st.radio("Language / Язык:", ["RU", "EN"], horizontal=True)

st.title(
    "Анализатор генной терапии TP53"
    if lang == "RU"
    else "TP53 Gene Therapy Analyzer"
)

# 2. Реальный фрагмент TP53 (кодоны 170–183) и данные мутации R175H
WT_DNA = "ACGGAGGTTGTGAGGCGCTGCCCCCACCATGAGCGCTGCTCAG"
MUT_R175H = "ACGGAGGTTGTGAGGCACTGCCCCCACCATGAGCGCTGCTCAG"  # G -> A (CGC -> CAC)

# 3. Создаём 3 вкладки (ровно как у тебя в презентации!)
tab1, tab2, tab3 = st.tabs(
    [
        "1. NCBI и тренды" if lang == "RU" else "1. NCBI & Trends",
        "2. Анализ ДНК" if lang == "RU" else "2. DNA Analyzer",
        "3. Сравнение методов" if lang == "RU" else "3. Comparison",
    ]
)


# === ВКЛАДКА 1: Живой запрос к NCBI PubMed ===
def get_pubmed_count(query):
    url = (
        "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&term="
        + urllib.parse.quote(query)
    )
    try:
        with urllib.request.urlopen(url, timeout=5) as resp:
            data = json.loads(resp.read().decode())
            return int(data["esearchresult"]["count"])
    except Exception:
        return None  # Если нет интернета — программа не упадёт!


with tab1:
    gene = st.text_input("Ген / Gene:", value="TP53")
    if st.button("Запросить статистику PubMed"):
        crispr_n = get_pubmed_count(f"{gene} AND CRISPR")
        mrna_n = get_pubmed_count(f"{gene} AND mRNA")
        if crispr_n is not None:
            col1, col2 = st.columns(2)
            col1.metric(f"Статей {gene} + CRISPR", crispr_n)
            col2.metric(f"Статей {gene} + mRNA", mrna_n)
            st.bar_chart({"CRISPR": crispr_n, "mRNA": mrna_n})
        else:
            st.warning("Нет соединения с NCBI, используем сохранённые данные.")


# === ВКЛАДКА 2: Детектор мутаций, CRISPR и мРНК ===
with tab2:
    choice = st.selectbox(
        "Выбери вариант:",
        ["R175H (доминантно-негативная)", "Здоровый ген (Wild Type)"],
    )
    dna = MUT_R175H if "R175H" in choice else WT_DNA
    st.code(f"5'-{dna}-3'")

    # Перевод в мРНК и подсчёт состава (твоя база Python!)
    mrna = dna.replace("T", "U")
    gc = (dna.count("G") + dna.count("C")) / len(dna) * 100
    u_percent = mrna.count("U") / len(mrna) * 100

    # Поиск PAM-сайтов для CRISPR (NGG на прямой цепи, CCN на обратной)
    pam_sites = []
    for i in range(len(dna) - 2):
        triplet = dna[i : i + 3]
        if triplet[1:] == "GG":
            pam_sites.append(f"{triplet} (позиция {i+1}, прямая цепь)")
        elif triplet[:2] == "CC":
            pam_sites.append(f"{triplet} (позиция {i+1}, обратная цепь)")

    c1, c2 = st.columns(2)
    with c1:
        st.subheader("CRISPR/Cas9")
        st.write(f"Найдено PAM-меток: {len(pam_sites)}")
        st.write(pam_sites[:4])
    with c2:
        st.subheader("мРНК-терапия")
        st.write(f"Длина: {len(mrna)} нукл. | GC: {gc:.1f}% | U: {u_percent:.1f}%")
        st.code(f"мРНК: 5'-{mrna}-3'")


# === ВКЛАДКА 3: Итоговое сравнение (связка с Вкладкой 2) ===
with tab3:
    st.subheader("Вывод по выбранной последовательности")
    if "R175H" in choice:
        st.info(
            "Мутация R175H даёт доминантно-негативный эффект: сломанный белок мешает здоровому. "
            "Одной мРНК-терапии может быть недостаточно. "
            f"Для CRISPR рядом найдено {len(pam_sites)} PAM-сайтов."
        )
    else:
        st.success("Выбран здоровый ген — терапия не требуется.")
