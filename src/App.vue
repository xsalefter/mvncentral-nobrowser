<template>
  <main class="wrapper">
    <h1>Maven Central Javascript Demo</h1>
    <div>
      Put something like:
      <pre>https://dl.cloudsmith.io/&lt;token&gt;/&lt;org&gt;/&lt;repoId&gt;/maven/com/kill-bill/billing/plugin/java/aviate-plugin/maven-metadata.xml</pre>
      Will load version correctly.
    </div>
    <div>
      On the other hand if you put something like:
      <pre>https://repo1.maven.org/maven2/com/kill-bill/billing/plugin/java/aviate-plugin/maven-metadata.xml</pre>
      It will throw an error. Javascript cannot even load the CORS error messages here, because it is designed that way.
    </div>

    <form @submit.prevent="onFormSubmit">
      Url: <input v-model="url" /><br/><br/>
      <button type="submit">Send</button>
    </form>
    <p v-if="url">Latest Version: {{ latestVersion }}</p>
    <p v-else>Enter valid maven-metadata.xml URL and submit</p>
    <p v-if="error" style="color: #820003">{{ error }}</p>
  </main>
</template>

<script setup lang="ts">

import { ref } from "vue";
import axios from "axios";
import X2JS from "x2js";

const url = ref<string>();
const latestVersion = ref<string>();
const error = ref<string>();

const onFormSubmit = async () => {
  console.log("Fetching url: ", url.value);
  try {
    latestVersion.value = await getLatestVersion(url.value!);
  } catch (e: any) {
    error.value = `Cannot fetch latest version: ${e.message}`;
  }
};

const getLatestVersion = async (url: string) => {
  const response = await axios.get(url);
  const x2js = new X2JS();
  const mavenMetaData: any = x2js.xml2js(response.data);
  return mavenMetaData.metadata.versioning.latest;
}
</script>

<style scoped>
h1 {
  font-size: 2.8rem;
  margin: 0;
}

p {
  margin: 0;
  color: #475569;
}
</style>
