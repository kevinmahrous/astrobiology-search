<script setup>
import { computed } from "vue";
import { Bar, Line, Pie } from "vue-chartjs";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  ArcElement,
} from "chart.js";

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  ArcElement
);

const props = defineProps({
  publications: {
    type: Array,
    required: true,
  },
  animated: {
    type: Boolean,
    default: true,
  },
});

function generateColors(count) {
  return Array.from({ length: count }, (_, i) => {
    const hue = Math.floor((360 / count) * i);
    return `hsl(${hue}, 70%, 55%)`;
  });
}

const chartOptions = computed(() => ({
  responsive: true,
  plugins: {
    legend: { position: "top" },
    title: { display: false },
  },
  animation: props.animated ? {} : false,
}));

const keywordData = computed(() => {
  const keywordCounts = {};
  props.publications.forEach((pub) => {
    if (pub.keywords && typeof pub.keywords === "string") {
      pub.keywords.split(",").forEach((k) => {
        const kw = k.trim().toLowerCase();
        if (!kw) return;
        keywordCounts[kw] = (keywordCounts[kw] || 0) + 1;
      });
    }
  });
  const topKeywords = Object.entries(keywordCounts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 10);

  const colors = generateColors(topKeywords.length);

  return {
    labels: topKeywords.map((k) => k[0]),
    datasets: [
      {
        label: "Keyword Frequency",
        data: topKeywords.map((k) => k[1]),
        backgroundColor: colors,
      },
    ],
  };
});

const yearData = computed(() => {
  const yearCounts = {};
  props.publications.forEach((pub) => {
    const year = pub.pubDate?.slice(0, 4);
    if (year) yearCounts[year] = (yearCounts[year] || 0) + 1;
  });

  const years = Object.keys(yearCounts).sort();
  return {
    labels: years,
    datasets: [
      {
        label: "Publications per Year",
        data: years.map((y) => yearCounts[y]),
        borderColor: "#28a745",
        backgroundColor: "#28a745",
        fill: false,
      },
    ],
  };
});

const journalData = computed(() => {
  const journalCounts = {};
  props.publications.forEach((pub) => {
    if (pub.journal) {
      journalCounts[pub.journal] = (journalCounts[pub.journal] || 0) + 1;
    }
  });

  const topJournals = Object.entries(journalCounts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 5);

  const colors = generateColors(topJournals.length);

  return {
    labels: topJournals.map((j) => j[0]),
    datasets: [
      {
        label: "Top Journals",
        data: topJournals.map((j) => j[1]),
        backgroundColor: colors,
      },
    ],
  };
});

const monthData = computed(() => {
  const monthCounts = Array(12).fill(0);
  props.publications.forEach((pub) => {
    const month = pub.pubDate?.slice(5, 7);
    if (month) {
      const mIndex = parseInt(month, 10) - 1;
      if (mIndex >= 0 && mIndex < 12) monthCounts[mIndex]++;
    }
  });

  const months = [
    "Jan",
    "Feb",
    "Mar",
    "Apr",
    "May",
    "Jun",
    "Jul",
    "Aug",
    "Sep",
    "Oct",
    "Nov",
    "Dec",
  ];

  const colors = generateColors(12);

  return {
    labels: months,
    datasets: [
      {
        label: "Publications by Month",
        data: monthCounts,
        backgroundColor: colors,
      },
    ],
  };
});
</script>

<template>
  <div class="visualizations">
    <h2 class="insights-title">Data Insights</h2>

    <h3 class="insights-title">
      Note: it takes a few minutes to create the visualizations and graphs when
      using local data, so be patient.
    </h3>

    <div class="chart">
      <Bar :data="keywordData" :options="chartOptions" />
    </div>

    <div class="chart">
      <Line :data="yearData" :options="chartOptions" />
    </div>

    <div class="chart">
      <Pie :data="journalData" :options="chartOptions" />
    </div>

    <div class="chart">
      <Bar :data="monthData" :options="chartOptions" />
    </div>
  </div>
</template>

<style scoped>
.visualizations {
  margin-top: 2rem;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  justify-items: center;
}

.insights-title {
  grid-column: 1 / -1;
  text-align: center;
}

.chart {
  max-width: 600px;
  width: 100%;
}
</style>
