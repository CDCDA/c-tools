<template>
  <div class="float-buttons" v-drag="{ dragSelf: true }">
    <div class="base-btn-wrap" @click="toggleSettingPanel">
      <slot name="base-btn">
        <div class="base-btn">
          <svg-icon iconName="otherSvg-设置" class="setting-icon" />
        </div>
      </slot>
    </div>
    <div v-if="props.type === 'panel'" class="float-btns-panel-wrap" :class="{ show: isSettingPanelVisible }">
      <slot name="btns"> </slot>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { vDrag } from "@/directive/drag.ts";
const props = defineProps({
  type: {
    type: String,
    default: "panel",
  },
});
const emit = defineEmits(["baseClick"]);
const isSettingPanelVisible = ref(false);

const toggleSettingPanel = () => {
  if (props.type === "panel") {
    isSettingPanelVisible.value = !isSettingPanelVisible.value;
    console.log(isSettingPanelVisible.value);
  } else {
    emit("baseClick");
  }
};
</script>

<style scoped lang="scss">
.float-buttons {
  position: fixed; // 拖拽时，指令会修改这个元素的 top 和 left
  top: calc(100% - 92px);
  left: calc(100% - 67px);
  display: flex;
  align-items: center;
  z-index: 1000;
  // 确保父容器能够包裹住内容
  height: 40px;
}

.base-btn-wrap {
  z-index: 10;
  flex-shrink: 0; // 防止被挤压
}

.base-btn-wrap {
  z-index: 10;
}

.base-btn {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.setting-icon {
  font-size: 24px;
}

.float-btns-panel-wrap {
  position: absolute;
  right: 45px;
  top: 50%;
  transform: translateY(-50%) translateX(20%);

  padding: 0 10px;
  display: flex;
  align-items: center;
  background-color: #fff;
  border: 1px solid #e8e8e8;
  opacity: 0;
  transition: all 0.3s ease;
  overflow: hidden;
  height: 36px;
  white-space: nowrap;

  &.show {
    transform: translateY(-50%) translateX(0);
    opacity: 1;
  }
}
</style>
