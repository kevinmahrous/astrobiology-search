<script setup>
import { ref, onMounted, computed } from "vue";
import summariesData from "./summarize.json";
import Visualizations from "./components/Visualizations.vue";
import KnowledgeGraph from "./components/KnowledgeGraph.vue";

import localPublications from "./publications.json";

const useLocalData = ref(false);
const viewMode = ref("grid");
const loadedCount = ref(0);
let totalCount = 0;
const publications = ref([]);
const selectedArticle = ref(null);
const searchQuery = ref("");

const csvUrl =
  "https://raw.githubusercontent.com/jgalazka/SB_publications/refs/heads/main/SB_publication_PMC.csv";

const getPMCId = (url) => {
  const match = url?.match(/PMC\d+/);
  return match ? match[0] : null;
};

const getArticleUrl = (article) => {
  if (article.link?.startsWith("http")) return article.link;
  if (article.pmc_id)
    return `https://www.ncbi.nlm.nih.gov/pmc/articles/${article.pmc_id}/`;
  return "#";
};

const loadLocalData = () => {
  publications.value = localPublications.map((pub) => ({
    ...pub,
    pmc_id: pub.pmc_id || getPMCId(pub.link),
  }));
  loadedCount.value = localPublications.length;
  totalCount = localPublications.length;
  useLocalData.value = true;
};

const summaries = {};
summariesData.forEach((s) => {
  const pmcId = getPMCId(s.Link);
  if (pmcId) summaries[pmcId] = { summary: s.Summary };
});

const delay = (ms) => new Promise((res) => setTimeout(res, ms));

function extractTextInOrder(node) {
  let parts = [];
  node.childNodes.forEach((child) => {
    if (child.nodeType !== 1) return;
    switch (child.tagName.toLowerCase()) {
      case "p":
        parts.push(child.textContent.trim());
        break;
      case "sec":
        const secTitle = child.querySelector("title")?.textContent.trim();
        if (secTitle) parts.push(secTitle);
        parts.push(extractTextInOrder(child));
        break;
      case "fig":
      case "table-wrap":
      case "supplementary-material":
        const label = child.querySelector("label")?.textContent || "";
        const caption = child.querySelector("caption")?.textContent || "";
        if (label || caption)
          parts.push([label, caption].filter(Boolean).join(": "));
        break;
      default:
        parts.push(extractTextInOrder(child));
    }
  });
  return parts.filter(Boolean).join("\n\n");
}

const fetchPublications = async () => {
  const res = await fetch(csvUrl);
  const text = await res.text();
  const lines = text
    .split("\n")
    .slice(1)
    .filter((line) => line.trim() !== "");
  totalCount = lines.length;

  for (const line of lines) {
    if (!line.trim()) continue;
    const [title, link] = line.split(",");
    const pmcId = getPMCId(link.trim());
    if (!pmcId) continue;

    const proxyUrl = `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=${pmcId}&retmode=xml`;

    try {
      const xmlRes = await fetch(proxyUrl);
      const xmlText = await xmlRes.text();
      const parser = new DOMParser();
      const xmlDoc = parser.parseFromString(xmlText, "application/xml");

      const keywords = Array.from(xmlDoc.querySelectorAll("kwd")).map((k) =>
        k.textContent.trim()
      );
      const articleTitleNode = xmlDoc.querySelector("article-title");
      const articleTitle = articleTitleNode
        ? articleTitleNode.textContent
        : title.trim();
      const authors = Array.from(xmlDoc.querySelectorAll("contrib")).map(
        (c) => {
          const surname = c.querySelector("surname")?.textContent || "";
          const given = c.querySelector("given-names")?.textContent || "";
          return `${given} ${surname}`.trim();
        }
      );
      const pubDateNode = xmlDoc.querySelector("pub-date");
      const pubDate = pubDateNode
        ? `${pubDateNode.querySelector("year")?.textContent || ""}-${
            pubDateNode.querySelector("month")?.textContent || "01"
          }-${pubDateNode.querySelector("day")?.textContent || "01"}`
        : "";
      const abstractNode = xmlDoc.querySelector("abstract");
      const abstract = abstractNode
        ? abstractNode.textContent.replace(/\s+/g, " ")
        : "";
      const bodyNode = xmlDoc.querySelector("body");
      const bodyText = bodyNode ? extractTextInOrder(bodyNode) : "";
      const fullText = [abstract, bodyText].filter(Boolean).join("\n\n");
      const journal = xmlDoc.querySelector("journal-title")?.textContent || "";

      publications.value.push({
        title: articleTitle,
        link: link.trim(),
        pmc_id: pmcId,
        authors,
        pubDate,
        abstract,
        fullText,
        journal,
        keywords: keywords.join(", ") || "",
        summary: summaries[pmcId]?.summary || "",
      });
    } catch (err) {
      console.error("Failed to fetch", link, err);
    } finally {
      loadedCount.value++;
      await delay(100);
    }
  }
};

const openArticle = (article) => (selectedArticle.value = article);

const openSummary = (article) => {
  const pmcId = article.pmc_id || getPMCId(article.link);
  if ((pmcId && summaries[pmcId]) || article.summary) {
    selectedArticle.value = {
      ...article,
      fullText: (pmcId && summaries[pmcId]?.summary) || article.summary,
      isSummary: true,
    };
  } else alert("No summary available for this article.");
};

const openOriginal = (article) => {
  const url = getArticleUrl(article);
  if (url && url !== "#") window.open(url, "_blank");
  else alert("No valid URL available.");
};

const backToGrid = () => (selectedArticle.value = null);

const filteredPublications = computed(() => {
  if (!searchQuery.value.trim()) return publications.value;
  const terms =
    searchQuery.value.match(/\w+:"[^"]+"|\w+:[^\s]+|"[^"]+"|\S+/g) || [];
  return publications.value.filter((pub) =>
    terms.every((term) => {
      const hasPrefix = term.includes(":");
      if (hasPrefix) {
        const [field, ...rest] = term.split(":");
        let value = rest.join(":").toLowerCase();
        if (value.startsWith('"') && value.endsWith('"'))
          value = value.slice(1, -1);
        switch (field.toLowerCase()) {
          case "title":
            return pub.title.toLowerCase().includes(value);
          case "abstract":
            return pub.abstract.toLowerCase().includes(value);
          case "keywords":
            return (pub.keywords || "").toLowerCase().includes(value);
          case "journal":
            return pub.journal.toLowerCase().includes(value);
          case "summary":
            return (pub.summary || "").toLowerCase().includes(value);
          case "date":
            if (value.includes("..")) {
              const [start, end] = value.split("..");
              return pub.pubDate >= start && pub.pubDate <= end;
            }
            return pub.pubDate.includes(value);
          default:
            return false;
        }
      } else {
        let val = term.toLowerCase();
        if (val.startsWith('"') && val.endsWith('"')) val = val.slice(1, -1);
        return (
          pub.title.toLowerCase().includes(val) ||
          pub.abstract.toLowerCase().includes(val) ||
          pub.journal.toLowerCase().includes(val) ||
          (pub.summary || "").toLowerCase().includes(val) ||
          (pub.keywords || "").toLowerCase().includes(val) ||
          pub.pubDate.includes(val)
        );
      }
    })
  );
});

onMounted(() => {
  if (!useLocalData.value) fetchPublications();
});
</script>

<template>
  <div class="floating-buttons">
  <a
    href="https://github.com/kevinmahrous/astrobiology-search"
    target="_blank"
    class="circle-btn"
    title="Astrobiology Search Repo"
  >
    Open Source
  </a>
  <a
    href="https://github.com/kevinmahrous"
    target="_blank"
    class="circle-btn"
    title="My GitHub Profile"
  >
    Kevin Mahrous
  </a>
</div>
  <div class="container">
    <h1>Astrobiology Search</h1>
    <div class="toggle-buttons">
      <button
        @click="viewMode = 'grid'"
        :class="{ active: viewMode === 'grid' }"
      >
        Grid
      </button>
      <button
        @click="viewMode = 'charts'"
        :class="{ active: viewMode === 'charts' }"
      >
        Charts
      </button>
      <button @click="loadLocalData">Load Local Data</button>
    </div>

    <div class="search-wrapper" v-if="!selectedArticle">
      <input
        v-model="searchQuery"
        placeholder="Search publications (e.g., title:COVID abstract:vaccine)"
      />
    </div>
    <p class="search-help" v-if="!selectedArticle">
      Search with <strong>title:</strong>, <strong>abstract:</strong>,
      <strong>journal:</strong>, <strong>keywords:</strong>,
      <strong>summary:</strong>, <strong>date:</strong> (YYYY-MM-DD or range
      YYYY-MM-DD..YYYY-MM-DD).<br />
      Use quotes for exact phrases, e.g. <code>abstract:"COVID vaccine"</code>.
    </p>

    <div v-if="loadedCount < totalCount" class="loading-bar">
      <div
        class="progress"
        :style="{ width: (loadedCount / totalCount) * 100 + '%' }"
      ></div>
      <span>Loaded {{ loadedCount }} / {{ totalCount }}</span>
    </div>

    <div v-if="!selectedArticle">
      <div v-if="viewMode === 'grid'" class="grid">
        <div class="card" v-for="pub in filteredPublications" :key="pub.link">
          <h3>{{ pub.title }}</h3>
          <p class="meta">{{ pub.journal }} | {{ pub.pubDate }}</p>
          <p v-if="pub.keywords" class="keywords">
            Keywords: {{ pub.keywords }}
          </p>
          <p class="abstract">
            Abstract:
            {{
              pub.abstract.length > 120
                ? pub.abstract.slice(0, 120) + "..."
                : pub.abstract || "No abstract"
            }}
          </p>
          <div class="buttons">
            <button @click="openArticle(pub)">Read</button>
            <button @click="openOriginal(pub)">Open Original</button>
            <button @click="openSummary(pub)">Read Summary</button>
          </div>
        </div>
      </div>

      <div v-else-if="viewMode === 'charts'">
        <Visualizations
          :publications="filteredPublications"
          :animated="!useLocalData"
        />
        <br></br>
        <KnowledgeGraph :publications="filteredPublications" />
      </div>
    </div>

    <div v-if="selectedArticle" class="full-article">
      <button class="back-btn" @click="backToGrid">Back</button>
      <h2>{{ selectedArticle.title }}</h2>
      <p v-if="selectedArticle.isSummary" class="summary-label">
        Summary (AI generated)
      </p>
      <p class="meta">
        {{ selectedArticle.journal }} | {{ selectedArticle.pubDate }}
      </p>
      <hr />
      <div class="full-text">{{ selectedArticle.fullText }}</div>
      <button @click="openOriginal(selectedArticle)">Open Original</button>
    </div>
  </div>

</template>

<style>
.container {
  padding: 2rem 1rem;
  margin: auto;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  max-width: 1200px;
}
h1 {
  text-align: center;
  margin-bottom: 1.5rem;
  font-size: 2rem;
  color: #222;
}
.search-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 0.5rem;
}
.search-wrapper input {
  width: 100%;
  max-width: 500px;
  padding: 0.6rem 1rem;
  font-size: 1rem;
  border-radius: 8px;
  border: 1px solid #ccc;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  transition: all 0.2s;
}
.search-wrapper input:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 4px 10px rgba(0, 123, 255, 0.2);
}
.search-help {
  font-size: 0.85rem;
  color: #555;
  text-align: center;
  margin-bottom: 1rem;
}
.toggle-buttons {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin: 1.5rem 0;
}
.toggle-buttons button {
  flex: unset;
  min-width: 100px;
  padding: 0.6rem 1.2rem;
  font-size: 1rem;
}
.loading-bar {
  position: relative;
  height: 20px;
  background: #eee;
  border-radius: 10px;
  margin-bottom: 1rem;
  overflow: hidden;
}
.loading-bar .progress {
  height: 100%;
  background: #007bff;
  transition: width 0.3s ease;
}
.loading-bar span {
  position: absolute;
  width: 100%;
  top: 50%;
  left: 0;
  text-align: center;
  transform: translateY(-50%);
  font-size: 0.85rem;
  color: #333;
  pointer-events: none;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.2rem;
}
.card {
  background: #fff;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: transform 0.2s, box-shadow 0.2s;
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 25px rgba(0, 0, 0, 0.1);
}
.card h3 {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
  color: #007bff;
}
.summary-label {
  background: #ffe58a;
  padding: 0.3rem 0.6rem;
  border-radius: 6px;
  display: inline-block;
  margin-bottom: 0.8rem;
  font-size: 0.9rem;
}
.card .meta {
  font-size: 0.85rem;
  color: #555;
  margin-bottom: 0.5rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
.card .abstract {
  flex: 1;
  color: #444;
  margin-bottom: 0.8rem;
}
.card .keywords {
  font-size: 0.85rem;
  margin-bottom: 0.8rem;
  color: #555;
}
.buttons {
  display: flex;
  gap: 0.5rem;
}
button {
  flex: 1;
  padding: 0.5rem 0.8rem;
  border: none;
  background-color: #007bff;
  color: white;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.2s;
}
button:hover {
  background-color: #0056b3;
  transform: translateY(-1px);
}
a {
  color: white;
  text-decoration: none;
}
.full-article {
  padding: 1.5rem;
  background: #fdfdfd;
  border-radius: 12px;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.05);
}
.full-article h2 {
  color: #007bff;
  margin-bottom: 0.5rem;
}
.full-article .meta {
  font-size: 0.9rem;
  color: #555;
  margin-bottom: 1rem;
}
.full-article hr {
  border: none;
  border-top: 1px solid #ddd;
  margin-bottom: 1rem;
}
.full-text {
  white-space: pre-line;
  line-height: 1.6;
  color: #444;
}
.full-article a {
  flex: 1;
  padding: 0.5rem 0.8rem;
  border: none;
  background-color: #007bff;
  color: white;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.2s;
}
.full-article a:hover {
  background-color: #0056b3;
}
@media (max-width: 600px) {
  .card {
    padding: 1rem;
  }
  .card h3 {
    font-size: 1rem;
  }
  button {
    font-size: 0.9rem;
  }
}
.floating-buttons {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  z-index: 1000;
}

.circle-btn {
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  width: 140px;
  height: 60px;
  background-color: #007bff; 
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: transform 0.2s, background-color 0.2s;
  text-align: center;
  font-weight:bold;
}

.circle-btn:hover {
  background-color: #0056b3; 
  transform: translateY(-5px);
}
</style>
