<template>
    <base-card>
        <base-button :mode="storedResBtnMode" @click="setSelectedTab('stored-resources')">Stored Resource</base-button>
        <base-button :mode="addResBtnMode" @click="setSelectedTab('add-resource')">Add Resource</base-button>
    </base-card>
    <KeepAlive>
        <component :is="selectedTab"></component>
    </KeepAlive>
</template>

<script>
import AddResource from './AddResource.vue';
import StoredResources from './StoredResources.vue';

export default {
    components: {
        StoredResources,
        AddResource
    },
    computed: {
        addResBtnMode() {
            return this.selectedTab === 'add-resource' ? null : 'flat'
        },
        storedResBtnMode() {
            return this.selectedTab === 'stored-resources' ? null : 'flat'
        }
    },
    provide() {
        return {
            resource: this.storedResource,
            addResource: this.addResource,
            deleteResource: this.deleteResource
        }
    },
    data() {
        return {
            selectedTab: 'stored-resources',
            storedResource: [
                {
                    id: 'official-documentation',
                    title: 'Vue Official Documentation',
                    description: 'Official Vue Documentation, to learn vue.js The Progressive JavaScript Framework.',
                    link: 'https://vuejs.org'
                },
                {
                    id: 'google',
                    title: 'Google',
                    description: 'Learn to Google.',
                    link: 'https://google.com'
                },
            ]
        }
    },
    methods: {
        setSelectedTab(tab) {
            this.selectedTab = tab
        },
        addResource(title, desc, link) {
            const newResource = {
                id: Date.now().toString(),
                title: title,
                description: desc,
                link: link
            }
            this.storedResource.push(newResource)
            this.selectedTab = 'stored-resources'
        },
        deleteResource(resId) {
            const resIndex = this.storedResource.findIndex(r => r.id === resId)
            this.storedResource.splice(resIndex, 1)
        }
    }
}

</script>