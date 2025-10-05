<script setup>
import { ref, onMounted, watch } from "vue";
import { DataSet, Network } from "vis-network/standalone";

const props = defineProps({
  publications: {
    type: Array,
    required: true,
  },
  topKeywordCount: {
    type: Number,
    default: 50,
  },
});

const graphContainer = ref(null);
let network = null;

const generateGraph = () => {
  const keywordCounts = {};

  props.publications.forEach((pub) => {
    let keywordsArray = [];
    if (Array.isArray(pub.keywords)) {
      keywordsArray = pub.keywords;
    } else if (typeof pub.keywords === "string") {
      keywordsArray = pub.keywords.split(",");
    }

    keywordsArray.forEach((k) => {
      const kw = k.trim();
      if (!kw) return;
      keywordCounts[kw] = (keywordCounts[kw] || 0) + 1;
    });
  });

  const topKeywords = Object.entries(keywordCounts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, props.topKeywordCount)
    .map((k) => k[0]);

  const nodes = [];
  const edges = [];

  topKeywords.forEach((kw) => {
    nodes.push({ id: `kw-${kw}`, label: kw, color: "#f39c12", shape: "dot" });
  });

  props.publications.forEach((pub, idx) => {
    const pubId = `pub-${idx}`;
    nodes.push({ id: pubId, label: pub.title, color: "#3498db", shape: "box" });

    let keywordsArray = [];
    if (Array.isArray(pub.keywords)) {
      keywordsArray = pub.keywords;
    } else if (typeof pub.keywords === "string") {
      keywordsArray = pub.keywords.split(",");
    }

    keywordsArray.forEach((k) => {
      const kw = k.trim();
      if (!kw) return;
      if (topKeywords.includes(kw)) {
        edges.push({ from: pubId, to: `kw-${kw}` });
      }
    });
  });

  return { nodes: new DataSet(nodes), edges: new DataSet(edges) };
};

onMounted(() => {
  const { nodes, edges } = generateGraph();
  network = new Network(
    graphContainer.value,
    { nodes, edges },
    {
      nodes: { font: { size: 14 }, borderWidth: 1 },
      edges: { color: "#888", arrows: { to: false } },
      physics: {
        stabilization: true,
        barnesHut: { gravitationalConstant: -3000 },
      },
      interaction: { hover: true, tooltipDelay: 200 },
      layout: { improvedLayout: false },
    }
  );
});

watch(
  () => props.publications,
  () => {
    if (network) {
      const { nodes, edges } = generateGraph();
      network.setData({ nodes, edges });
    }
  }
);
</script>

<template>
  <div
    ref="graphContainer"
    style="
      height: 600px;
      width: 100%;
      border: 1px solid #ddd;
      border-radius: 10px;
    "
  ></div>
</template>

<style scoped></style>
