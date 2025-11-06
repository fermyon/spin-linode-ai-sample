<script setup lang="ts">
import { computed, getCurrentInstance, ref, watch, onMounted } from 'vue'
import type {Ref} from 'vue'
import {useRoute, useRouter, RouterLink} from 'vue-router';
import {useProductsStore, type Product} from '@/stores/products';
import { useUserStore, type User } from '@/stores/users';
import { marked } from 'marked';

const product: Ref<Product | undefined> = ref(undefined);
const isGenerating: Ref<boolean> = ref(false)
const selectedUserId: Ref<number> = ref(0);
const router = useRouter();
const route = useRoute();
const productsStore = useProductsStore();
const userStore = useUserStore();
const aiResponse = ref('')
const ellapsedTime: Ref<number> = ref(0);
const activeTab: Ref<string> = ref('general');
const hasIdentity: Ref<boolean> = ref(false);

const productPrice = computed(()=> {
    const currency = "$";
    if(!product.value){
        return `${currency}0.00`;
    }
    return `${currency}${product.value!.price.toFixed(2)}`
})

watch(() => route.params.id, (newId) => {

    let found = productsStore.products.find(product => product.id === newId);
    if (!found) {
        
        router.replace('/not-found')
    }else{
    product.value = found
    }
    
}, { immediate: true })

// Load identity from localStorage and auto-generate personalized description
onMounted(() => {
    const savedIdentity = localStorage.getItem('selectedIdentity')
    if (savedIdentity) {
        selectedUserId.value = parseInt(savedIdentity)
        hasIdentity.value = true
        // Auto-generate personalized description when page loads with identity
        if (product.value) {
            generateProductDescription()
        }
    }
})


async function generateProductDescription(event?: Event) {
    if (selectedUserId.value == 0) {
        return
    }
    isGenerating.value = true
    let selectedIdentity = userStore.users.find(user => user.id == selectedUserId.value);
    try{
        if (!!selectedIdentity) {
            const payload = {
                productDescription: product.value!.description,
                customer: {
                    firstName: selectedIdentity.firstName,
                    lastName: selectedIdentity.lastName,
                    gender: selectedIdentity.gender,
                    nationality: selectedIdentity.nationality,
                    age: selectedIdentity.age,
                    recentPurchases: selectedIdentity.purchaseHistory
                }
            };
            const startTime = Date.now();
            const response = await fetch("/api/personalize-with-streaming", {
                body: JSON.stringify(payload),
                method: "POST",
                headers: {
                "content-type": "application/json"
                }
            });
            const endTime = Date.now();
            isGenerating.value = false
            const reader = response.body!.getReader();
            
            ellapsedTime.value = endTime - startTime;
            const decoder = new TextDecoder('utf-8');
            let accumulatedMarkdown = '';
            while (true) {
                const { done, value } = await reader.read();
                if (done) break;
                const chunk = decoder.decode(value, { stream: true });
                accumulatedMarkdown += chunk;
                aiResponse.value = await marked.parse(accumulatedMarkdown);
            }
            // Don't automatically switch tabs - let user choose
            // Scroll to bottom when streaming is complete
            window.scrollTo({
                top: document.body.scrollHeight,
                behavior: 'smooth'
            });
            }
        }
        catch (error) {
            console.log(`Error happened: ${error}`);
        }
        finally {
            isGenerating.value = false
            if (event) {
                event.preventDefault();
                return false;
            }
        }
     
}
</script>
<template>
    <main v-if="!!product" class="max-w-5xl">
        <aside class="mb-2"><RouterLink class="text-lg text-purple-600" to="/">&lt; Go Back</RouterLink></aside>
        <h1 class="text-gray-800 text-5xl mb-2">{{ product!.name }}</h1>
        <header class="flex flex-row items-start mb-10 mt-5">
            <img :src="product.image" class="mr-8 max-w-md max-h-md"/>
            <div class="flex flex-col">
                <h1 class="text-gray-800 text-4xl mb-2 font-bold">{{ productPrice }}</h1>
                <h2 class="text-gray-800 text-lg mb-2 leading-relaxed">{{ product!.shortDescription }}</h2>
                <h2 class="text-gray-800 text-lg leading-relaxed">🏷️ Category: {{ product!.category }}</h2>
            </div>
        </header>

        <!-- Tabbed Product Description Section -->
        <div class="mb-10">
            <div class="border-b border-gray-200">
                <nav class="-mb-px flex justify-center space-x-8">
                    <button
                        @click="activeTab = 'general'"
                        :class="[
                            'py-3 px-6 border-b-2 font-semibold text-base rounded-t-lg transition-all duration-200',
                            activeTab === 'general'
                                ? 'border-purple-500 text-purple-600 bg-purple-50'
                                : 'border-transparent text-gray-500 hover:text-gray-700 hover:border-gray-300 hover:bg-gray-50'
                        ]"
                    >
                        General Description
                    </button>
                    <button
                        @click="activeTab = 'personalized'"
                        :disabled="!hasIdentity"
                        :class="[
                            'py-3 px-6 border-b-2 font-semibold text-base rounded-t-lg transition-all duration-200',
                            !hasIdentity 
                                ? 'border-transparent text-gray-400 cursor-not-allowed bg-gray-100'
                                : activeTab === 'personalized'
                                    ? 'border-purple-500 text-purple-600 bg-purple-50'
                                    : 'border-transparent text-gray-500 hover:text-gray-700 hover:border-gray-300 hover:bg-gray-50'
                        ]"
                    >
                        Personalized Description ✨
                        <span v-if="!hasIdentity" class="text-xs text-gray-400 ml-1">(Select identity on storefront)</span>
                    </button>
                </nav>
            </div>

            <div class="mt-6">
                <!-- General Description Tab -->
                <div v-if="activeTab === 'general'" class="text-gray-800 text-lg text-wrap leading-10">
                    {{ product!.description }}
                </div>

                <!-- Personalized Description Tab -->
                <div v-if="activeTab === 'personalized'">
                    <div v-if="!hasIdentity" class="text-center py-8">
                        <div class="text-gray-500 mb-4">
                            <svg class="mx-auto h-12 w-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                            </svg>
                        </div>
                        <h3 class="text-lg font-medium text-gray-900 mb-2">No Identity Selected</h3>
                        <p class="text-gray-500 mb-4">Please select an identity on the storefront to view personalized descriptions.</p>
                        <RouterLink to="/" class="inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md text-white bg-purple-600 hover:bg-purple-700">
                            Go to Storefront
                        </RouterLink>
                    </div>
                    
                    <div v-else-if="!aiResponse && !isGenerating" class="text-center py-8">
                        <button @click="generateProductDescription" 
                            class="inline-flex items-center px-6 py-3 border border-transparent text-base font-medium rounded-md text-white bg-gradient-to-r from-purple-600 to-blue-600 hover:from-purple-700 hover:to-blue-700 shadow-lg hover:shadow-xl transform hover:-translate-y-0.5 transition-all duration-200">
                            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                            </svg>
                            Generate Personalized Description
                        </button>
                    </div>

                    <div v-else-if="isGenerating" class="text-center py-8">
                        <div class="flex items-center justify-center">
                            <svg aria-hidden="true" class="w-8 h-8 text-gray-200 animate-spin dark:text-gray-600 fill-blue-600 mr-3" viewBox="0 0 100 101" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <path d="M100 50.5908C100 78.2051 77.6142 100.591 50 100.591C22.3858 100.591 0 78.2051 0 50.5908C0 22.9766 22.3858 0.59082 50 0.59082C77.6142 0.59082 100 22.9766 100 50.5908ZM9.08144 50.5908C9.08144 73.1895 27.4013 91.5094 50 91.5094C72.5987 91.5094 90.9186 73.1895 90.9186 50.5908C90.9186 27.9921 72.5987 9.67226 50 9.67226C27.4013 9.67226 9.08144 27.9921 9.08144 50.5908Z" fill="currentColor"/>
                                <path d="M93.9676 39.0409C96.393 38.4038 97.8624 35.9116 97.0079 33.5539C95.2932 28.8227 92.871 24.3692 89.8167 20.348C85.8452 15.1192 80.8826 10.7238 75.2124 7.41289C69.5422 4.10194 63.2754 1.94025 56.7698 1.05124C51.7666 0.367541 46.6976 0.446843 41.7345 1.27873C39.2613 1.69328 37.813 4.19778 38.4501 6.62326C39.0873 9.04874 41.5694 10.4717 44.0505 10.1071C47.8511 9.54855 51.7191 9.52689 55.5402 10.0491C60.8642 10.7766 65.9928 12.5457 70.6331 15.2552C75.2735 17.9648 79.3347 21.5619 82.5849 25.841C84.9175 28.9121 86.7997 32.2913 88.1811 35.8758C89.083 38.2158 91.5421 39.6781 93.9676 39.0409Z" fill="currentFill"/>
                            </svg>
                            <span class="text-gray-600">Generating personalized description...</span>
                        </div>
                    </div>

                    <div v-else class="text-gray-800 text-lg text-wrap leading-10" v-html="aiResponse"></div>
                </div>
            </div>
        </div>
    </main>
</template>
