<template>
    <base-dialog v-if="isFormInvalid" title="Invalid Input" @close="isFormInvalid = false">
        <p>Unfortunately, there are some errors in form</p>
        <p>Atleast one of the required field left empty</p>
    </base-dialog>
    <base-card>
        <form>
            <div>
                <label for="title">Title: </label>
                <input type="text" id="title" name="title" ref="titleInput">
            </div>
            <div>
                <label for="description">Description: </label>
                <textarea name="description" id="description" rows="3" ref="descInput"></textarea>
            </div>
            <div>
                <label for="link">Link: </label>
                <input type="url" name="link" id="link" ref="linkInput">
            </div>
            <base-button type="submit" @click.prevent="submitData">Add Resource</base-button>
        </form>
    </base-card>
</template>

<script>

export default {
    inject: [ 'addResource' ],
    data() {
        return {
            isFormInvalid: false
        }
    },
    methods: {
        submitData() {
            const enteredTitle = this.$refs.titleInput.value
            const enteredDesc = this.$refs.descInput.value
            const enteredLink = this.$refs.linkInput.value
            if(enteredLink.trim() === '' || enteredDesc.trim() === '' || enteredTitle.trim() === '') {
                this.isFormInvalid = true
                return;
            }
            this.addResource(enteredTitle, enteredDesc, enteredLink)
        }
    }
}

</script>

<style scoped>
label {
  font-weight: bold;
  display: block;
  margin-bottom: 0.5rem;
}

input,
textarea {
  display: block;
  width: 100%;
  font: inherit;
  padding: 0.15rem;
  border: 1px solid #ccc;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #3a0061;
  background-color: #f7ebff;
}

.form-control {
  margin: 1rem 0;
}
</style>