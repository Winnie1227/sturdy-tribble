<template>
  <div class="system-container">
    <div class="system-header">
      <h1>文化遗产图像智能修复系统</h1>
      <div class="connection-status" :class="backendStatusClass">
        后端状态: {{ backendStatusText }}
      </div>
    </div>
    <div class="main-content">
      <!-- 原始图像与绘制区域 -->
      <div class="original-image-section">
        <div class="section-border">
          <!-- 上传/图像/画布区域 -->
          <div class="image-upload-area" v-if="!originalImageUrl">
            <div class="upload-prompt" @click="triggerFileInput">
              <i class="fas fa-cloud-upload-alt"></i>
              <p>点击或拖放上传文物图像</p>
              <input
                type="file"
                accept="image/*"
                class="file-input"
                ref="fileInput"
                @change="handleImageUpload"
              >
            </div>
          </div>
          <div class="image-editor" v-else>
            <img
              :src="originalImageUrl"
              alt="待修复文物图像"
              class="original-image"
              @load="initCanvas"
              ref="originalImage"
            >
            <canvas
              ref="drawingCanvas"
              class="drawing-layer"
            ></canvas>
          </div>
          <!-- 工具栏 -->
          <div class="toolbar" v-if="originalImageUrl">
            <button
              class="tool-btn"
              :class="{ active: currentTool === 'brush' }"
              @click="setTool('brush')"
            >
              <i class="fas fa-paint-brush"></i> 画笔
            </button>
            <button
              class="tool-btn"
              :class="{ active: currentTool === 'eraser' }"
              @click="setTool('eraser')"
            >
              <i class="fas fa-eraser"></i> 橡皮擦
            </button>
            <button
              class="tool-btn"
              @click="clearDrawing"
            >
              <i class="fas fa-trash"></i> 清除
            </button>
            <div class="brush-size">
              <span class="brush-label">笔刷大小: {{ brushSize }}px</span>
              <input
                type="range"
                min="1"
                max="50"
                v-model="brushSize"
                class="size-slider"
              >
            </div>
            <!-- 模型选择 -->
            <div class="model-selector">
              <label>修复模型:</label>
              <select v-model="selectedModel" class="model-dropdown">
                <option value="pt_places2">Places2 (通用场景)</option>
                <option value="pt_celebahq">CelebA-HQ (人脸)</option>
              </select>
            </div>
            <!-- 尺寸选择 -->
            <div class="size-selector">
              <label>修复尺寸:</label>
              <select v-model="selectedSize" class="size-dropdown">
                <option value="256">256x256</option>
                <option value="512">512x512</option>
                <option value="768">768x768</option>
              </select>
            </div>
            <button
              class="repair-btn"
              @click="startRepair"
              :disabled="!hasDrawing || isLoading"
            >
              <i class="fas fa-magic" v-if="!isLoading"></i>
              <i class="fas fa-spinner fa-spin" v-else></i>
              {{ isLoading ? '修复中...' : '开始修复' }}
            </button>
          </div>
        </div>
      </div>
      <!-- 修复结果区域 -->
      <div class="results-section">
        <div class="section-title">
          <i class="fas fa-images"></i> 修复结果
        </div>
        <div class="results-grid">
          <div class="result-item">
            <div class="result-content">
              <img
                :src="originalImageUrl"
                alt="原始图像"
                class="result-image"
                v-if="originalImageUrl"
              >
              <div v-else class="no-result">
                <i class="fas fa-image"></i>
                <p>请先上传图像</p>
              </div>
            </div>
            <div class="result-label">
              <i class="fas fa-file-image"></i> 原图
            </div>
          </div>
          <div class="result-item">
            <div class="result-content">
              <img
                :src="repairResultUrl"
                alt="修复结果"
                class="result-image"
                v-if="repairResultUrl"
              >
              <div v-else class="no-result">
                <i class="fas fa-hourglass-half" v-if="isLoading"></i>
                <i class="fas fa-paint-brush" v-else-if="!hasDrawing"></i>
                <i class="fas fa-play-circle" v-else></i>
                <p v-if="!hasDrawing">请绘制掩码区域</p>
                <p v-else-if="isLoading">修复进行中...</p>
                <p v-else>点击"开始修复"查看结果</p>
              </div>
              <!-- 下载按钮添加文字提示（title属性） -->
              <button
                class="download-btn"
                @click="downloadResult"
                v-if="repairResultUrl"
                :disabled="isLoading"
                title="下载修复后的图像"
              >
                <i class="fas fa-download"></i> 下载结果
              </button>
            </div>
            <div class="result-label">
              <i class="fas fa-magic"></i> 修复图
            </div>
          </div>
        </div>
      </div>
      <!-- 操作说明 -->
      <div class="instructions-section">
        <div class="section-title">
          <i class="fas fa-info-circle"></i> 使用说明
        </div>
        <div class="instructions-content">
          <div class="instruction-item">
            <i class="fas fa-upload"></i>
            <span>上传需要修复的文物图像</span>
          </div>
          <div class="instruction-item">
            <i class="fas fa-paint-brush"></i>
            <span>使用画笔在图像上标记需要修复的区域（白色区域）</span>
          </div>
          <div class="instruction-item">
            <i class="fas fa-cog"></i>
            <span>选择合适的修复模型和尺寸</span>
          </div>
          <div class="instruction-item">
            <i class="fas fa-magic"></i>
            <span>点击"开始修复"按钮进行智能修复</span>
          </div>
          <div class="instruction-item">
            <i class="fas fa-download"></i>
            <span>修复完成后可下载结果图像</span>
          </div>
        </div>
      </div>
    </div>
    <!-- 加载中提示 -->
    <div class="loading-modal" v-if="isLoading">
      <div class="loading-content">
        <div class="spinner"></div>
        <p class="loading-text">{{ loadingMessage }}</p>
        <p class="loading-subtext">这可能需要几分钟时间，请耐心等待...</p>
      </div>
    </div>
    <!-- 调试面板 -->
    <div class="debug-panel" v-if="showDebug">
      <h3>调试信息</h3>
      <div class="debug-info">
        <p><strong>后端状态:</strong> {{ backendStatus }}</p>
        <p><strong>绘制状态:</strong> {{ hasDrawing ? '已绘制' : '未绘制' }}</p>
        <p><strong>当前工具:</strong> {{ currentTool }}</p>
        <p><strong>笔刷大小:</strong> {{ brushSize }}px</p>
        <p><strong>选择模型:</strong> {{ selectedModel }}</p>
        <p><strong>选择尺寸:</strong> {{ selectedSize }}</p>
        <p><strong>图像尺寸:</strong> {{ canvasSize.width }} x {{ canvasSize.height }}</p>
      </div>
      <button class="debug-toggle" @click="showDebug = !showDebug">
        {{ showDebug ? '隐藏调试' : '显示调试' }}
      </button>
    </div>
  </div>
</template>
<script setup>
import { ref, reactive, nextTick, onMounted, onUnmounted } from 'vue';
import axios from 'axios';
// 后端API配置
const API_CONFIG = {
  baseUrl: 'http://127.0.0.1:8000',
  repairEndpoint: '/api/inpaint',
  healthEndpoint: '/health',
  timeout: 180000 // 3分钟超时
};
// 状态变量
const originalImage = ref(null);
const drawingCanvas = ref(null);
const fileInput = ref(null);
const originalImageUrl = ref('');
const repairResultUrl = ref('');
const selectedFile = ref(null);
const currentTool = ref('brush');
const brushSize = ref(15);
const isDrawing = ref(false);
const lastPos = ref({ x: 0, y: 0 });
const hasDrawing = ref(false);
const isLoading = ref(false);
const loadingMessage = ref('');
const backendStatus = ref('checking');
const backendStatusText = ref('检查连接中...');
const backendStatusClass = ref('checking');
const showDebug = ref(false);
const canvasSize = reactive({ width: 0, height: 0 });
const selectedModel = ref('pt_places2');
const selectedSize = ref('512');
// 检查后端连接
const checkBackendConnection = async () => {
  try {
    backendStatus.value = 'checking';
    backendStatusText.value = '检查连接中...';
    backendStatusClass.value = 'checking';
    console.log('正在检查后端连接...');
    const response = await axios.get(API_CONFIG.baseUrl + API_CONFIG.healthEndpoint, {
      timeout: 5000
    });
    if (response.data && response.data.status === 'healthy') {
      backendStatus.value = 'connected';
      backendStatusText.value = '已连接';
      backendStatusClass.value = 'connected';
      console.log('✅ 后端服务连接正常');
      return true;
    } else {
      throw new Error('后端服务响应异常');
    }
  } catch (error) {
    backendStatus.value = 'disconnected';
    backendStatusText.value = '未连接';
    backendStatusClass.value = 'disconnected';
    console.error('❌ 后端服务连接失败:', error.message);
    if (error.code === 'ECONNABORTED') {
      backendStatusText.value = '连接超时';
    } else if (error.response) {
      backendStatusText.value = `服务器错误: ${error.response.status}`;
    } else if (error.request) {
      backendStatusText.value = '无法连接到服务器';
    }
    return false;
  }
};
// 触发文件选择
const triggerFileInput = () => {
  if (fileInput.value) {
    fileInput.value.click();
  }
};
// 处理图片上传
const handleImageUpload = (e) => {
  const file = e.target.files[0];
  if (file) {
    // 验证文件类型
    if (!file.type.startsWith('image/')) {
      alert('请上传有效的图片文件（JPEG、PNG等）');
      return;
    }
    // 验证文件大小（最大10MB）
    if (file.size > 10 * 1024 * 1024) {
      alert('图片文件大小不能超过10MB');
      return;
    }
    const reader = new FileReader();
    reader.onload = (event) => {
      originalImageUrl.value = event.target.result;
      selectedFile.value = file;
      hasDrawing.value = false;
      repairResultUrl.value = '';
      nextTick(() => {
        initCanvas();
      });
    };
    reader.onerror = () => {
      alert('文件读取失败，请重试或选择其他文件');
    };
    reader.readAsDataURL(file);
  }
};
// 初始化画布
const initCanvas = () => {
  if (!drawingCanvas.value || !originalImage.value) return;
  const canvas = drawingCanvas.value;
  const img = originalImage.value;
  
  // 设置画布尺寸与图片显示尺寸一致
  canvas.width = img.offsetWidth;
  canvas.height = img.offsetHeight;
  canvasSize.width = canvas.width;
  canvasSize.height = canvas.height;
  
  const ctx = canvas.getContext('2d');
  // 修改：初始化透明背景，而不是黑色
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  // 设置绘制样式
  ctx.globalCompositeOperation = 'source-over';
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  
  bindCanvasEvents(canvas);
  console.log('画布初始化完成，尺寸:', canvas.width, 'x', canvas.height);
};
// 绑定画布事件
const bindCanvasEvents = (canvas) => {
  // 移除旧的事件监听器
  canvas.removeEventListener('mousedown', startDrawing);
  canvas.removeEventListener('mousemove', draw);
  canvas.removeEventListener('mouseup', stopDrawing);
  canvas.removeEventListener('mouseleave', stopDrawing);
  canvas.removeEventListener('touchstart', startDrawingTouch);
  canvas.removeEventListener('touchmove', drawTouch);
  canvas.removeEventListener('touchend', stopDrawing);
  // 添加新的事件监听器
  canvas.addEventListener('mousedown', startDrawing);
  canvas.addEventListener('mousemove', draw);
  canvas.addEventListener('mouseup', stopDrawing);
  canvas.addEventListener('mouseleave', stopDrawing);
  canvas.addEventListener('touchstart', startDrawingTouch, { passive: false });
  canvas.addEventListener('touchmove', drawTouch, { passive: false });
  canvas.addEventListener('touchend', stopDrawing);
};
// 绘制逻辑
const startDrawing = (e) => {
  isDrawing.value = true;
  const pos = getCanvasCoordinates(e);
  lastPos.value = pos;
  drawPoint(pos.x, pos.y);
};
const startDrawingTouch = (e) => {
  e.preventDefault();
  if (e.touches.length === 0) return;
  const touch = e.touches[0];
  isDrawing.value = true;
  const pos = getTouchCoordinates(touch);
  lastPos.value = pos;
  drawPoint(pos.x, pos.y);
};
const draw = (e) => {
  if (!isDrawing.value) return;
  e.preventDefault();
  const pos = getCanvasCoordinates(e);
  drawLine(lastPos.value.x, lastPos.value.y, pos.x, pos.y);
  lastPos.value = pos;
};
const drawTouch = (e) => {
  e.preventDefault();
  if (!isDrawing.value || e.touches.length === 0) return;
  const touch = e.touches[0];
  const pos = getTouchCoordinates(touch);
  drawLine(lastPos.value.x, lastPos.value.y, pos.x, pos.y);
  lastPos.value = pos;
};
const stopDrawing = () => {
  if (isDrawing.value) {
    isDrawing.value = false;
  }
};
// 获取坐标
const getCanvasCoordinates = (e) => {
  if (!drawingCanvas.value) return { x: 0, y: 0 };
  const canvas = drawingCanvas.value;
  const rect = canvas.getBoundingClientRect();
  const scaleX = canvas.width / rect.width;
  const scaleY = canvas.height / rect.height;
  return {
    x: (e.clientX - rect.left) * scaleX,
    y: (e.clientY - rect.top) * scaleY
  };
};
const getTouchCoordinates = (touch) => {
  if (!drawingCanvas.value) return { x: 0, y: 0 };
  const canvas = drawingCanvas.value;
  const rect = canvas.getBoundingClientRect();
  const scaleX = canvas.width / rect.width;
  const scaleY = canvas.height / rect.height;
  return {
    x: (touch.clientX - rect.left) * scaleX,
    y: (touch.clientY - rect.top) * scaleY
  };
};
// 绘制点和线
// 绘制点和线 - 修改为半透明白色
const drawPoint = (x, y) => {
  if (!drawingCanvas.value) return;
  const ctx = drawingCanvas.value.getContext('2d');
  ctx.beginPath();
  ctx.arc(x, y, brushSize.value / 2, 0, Math.PI * 2);
  if (currentTool.value === 'brush') {
    ctx.fillStyle = 'rgba(255, 255, 255, 0.7)'; // 半透明白色
    ctx.fill();
    hasDrawing.value = true;
  } else {
    // 橡皮擦逻辑 - 清除绘制区域
    ctx.globalCompositeOperation = 'destination-out';
    ctx.fill();
    ctx.globalCompositeOperation = 'source-over';
  }
};

const drawLine = (x1, y1, x2, y2) => {
  if (!drawingCanvas.value) return;
  const ctx = drawingCanvas.value.getContext('2d');
  ctx.beginPath();
  ctx.moveTo(x1, y1);
  ctx.lineTo(x2, y2);
  ctx.lineWidth = brushSize.value;
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  if (currentTool.value === 'brush') {
    ctx.strokeStyle = 'rgba(255, 255, 255, 0.7)'; // 半透明白色
    ctx.stroke();
    hasDrawing.value = true;
  } else {
    // 橡皮擦逻辑 - 清除绘制区域
    ctx.globalCompositeOperation = 'destination-out';
    ctx.stroke();
    ctx.globalCompositeOperation = 'source-over';
  }
};
// 工具切换
const setTool = (tool) => {
  currentTool.value = tool;
  console.log('切换工具:', tool);
};
// 清除绘制
// 清除绘制
const clearDrawing = () => {
  if (drawingCanvas.value) {
    const ctx = drawingCanvas.value.getContext('2d');
    // 修改：清除画布为透明，而不是黑色
    ctx.clearRect(0, 0, drawingCanvas.value.width, drawingCanvas.value.height);
    hasDrawing.value = false;
    console.log('清除画布');
  }
};
// 开始修复
const startRepair = async () => {
  if (!selectedFile.value || !hasDrawing.value || isLoading.value) return;
  // 检查后端连接
  const isBackendConnected = await checkBackendConnection();
  if (!isBackendConnected) {
    alert('❌ 后端服务未启动！\n\n请确保：\n1. 后端服务运行在 http://127.0.0.1:8000\n2. 已安装所有必需的Python依赖\n3. 端口8000未被占用');
    return;
  }
  try {
    isLoading.value = true;
    loadingMessage.value = '正在准备修复数据...';
    const canvas = drawingCanvas.value;
    const ctx = canvas.getContext('2d');
    // 优化掩码处理 - 使用渐变阈值让边缘更柔和
    loadingMessage.value = '正在优化掩码...';
    const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
    const data = imageData.data;
    

    // 创建新的掩码canvas
    const maskCanvas = document.createElement('canvas');
    maskCanvas.width = canvas.width;
    maskCanvas.height = canvas.height;
    const maskCtx = maskCanvas.getContext('2d');
    
    // 将绘制区域转换为黑白掩码
    for (let i = 0; i < data.length; i += 4) {
      const r = data[i];
      const g = data[i + 1];
      const b = data[i + 2];
      const a = data[i + 3]; // 透明度
      
      // 如果有绘制内容（alpha > 0），则设为白色（需要修复）
      // 否则设为黑色（保留原图）
      const value = a > 10 ? 255 : 0; // 阈值处理
      
      const pixelIndex = (i / 4) * 4;
      data[i] = value;     // R
      data[i + 1] = value; // G
      data[i + 2] = value; // B
      data[i + 3] = 255;   // A - 完全不透明
    }
    
    maskCtx.putImageData(imageData, 0, 0);
    
    // 生成掩码 blob
    loadingMessage.value = '正在生成掩码文件...';
    const maskBlob = await new Promise((resolve) => {
      maskCanvas.toBlob((blob) => {
        if (!blob) {
          console.error('无法生成掩码Blob');
          resolve(null);
        } else {
          resolve(blob);
        }
      }, 'image/png');
    });
    if (!maskBlob) {
      throw new Error('无法生成掩码图像');
    }
    const formData = new FormData();
    formData.append('image', selectedFile.value);
    formData.append('mask', maskBlob, 'mask.png');
    formData.append('models', selectedModel.value); // 使用选择的模型
    formData.append('size', selectedSize.value); // 使用选择的尺寸
    loadingMessage.value = '正在发送修复请求...';
    console.log('开始发送修复请求到后端...');
    console.log('使用模型:', selectedModel.value);
    console.log('使用尺寸:', selectedSize.value);
    const response = await axios.post(API_CONFIG.baseUrl + API_CONFIG.repairEndpoint, formData, {
      headers: {
        'Content-Type': 'multipart/form-data'
      },
      timeout: API_CONFIG.timeout,
    });
    console.log("✅ 后端响应数据：", response.data);
    loadingMessage.value = '正在处理修复结果...';
    // 处理响应数据
    if (response.data && Array.isArray(response.data) && response.data.length > 0) {
      const firstModel = response.data[0];
      if (firstModel.output && Array.isArray(firstModel.output) && firstModel.output.length > 0) {
        const firstOutput = firstModel.output[0];
        if (firstOutput.file) {
          let fileUrl = firstOutput.file;
          // 处理文件路径
          if (fileUrl.startsWith('/files/')) {
            fileUrl = API_CONFIG.baseUrl + fileUrl;
          } else if (!fileUrl.startsWith('http')) {
            fileUrl = API_CONFIG.baseUrl + '/files/' + fileUrl;
          }
          // 添加时间戳避免缓存
          repairResultUrl.value = fileUrl + '?t=' + Date.now();
          console.log('✅ 修复结果URL:', repairResultUrl.value);
        } else {
          throw new Error('修复结果文件路径不存在');
        }
      } else {
        throw new Error('修复结果输出为空');
      }
    } else {
      throw new Error('修复结果结构异常');
    }
    isLoading.value = false;
    loadingMessage.value = '';
    backendStatus.value = '修复完成';
    backendStatusText.value = '修复完成';
    backendStatusClass.value = 'connected';
    console.log('🎉 图像修复完成！');
  } catch (error) {
    isLoading.value = false;
    loadingMessage.value = '';
    console.error('❌ 修复失败详情:', error);
    let errorMessage = '修复失败：';
    if (error.code === 'ECONNABORTED') {
      errorMessage = '⏰ 请求超时，修复过程耗时较长，请稍后重试';
    } else if (error.response) {
      errorMessage = `❌ 服务器返回 ${error.response.status} 错误`;
      if (error.response.data?.detail) {
        errorMessage += ` - ${error.response.data.detail}`;
      } else if (error.response.data?.message) {
        errorMessage += ` - ${error.response.data.message}`;
      }
    } else if (error.request) {
      errorMessage = '🔌 无法连接到后端服务器！\n\n请检查：\n• 后端服务是否启动\n• 端口8000是否被占用\n• 防火墙设置\n• 网络连接';
    } else {
      errorMessage = `❌ ${error.message}`;
    }
    alert(errorMessage);
    backendStatus.value = '修复失败';
    backendStatusText.value = '修复失败';
    backendStatusClass.value = 'disconnected';
  }
};
// 下载修复结果
const downloadResult = async () => {
  if (!repairResultUrl.value || isLoading.value) return;
  
  try {
    loadingMessage.value = '正在准备下载...';
    isLoading.value = true;
    
    console.log('开始下载修复结果:', repairResultUrl.value);
    
    // 方法1: 使用 fetch 获取图片并创建下载链接
    const response = await fetch(repairResultUrl.value);
    if (!response.ok) {
      throw new Error(`下载失败: ${response.status} ${response.statusText}`);
    }
    
    const blob = await response.blob();
    
    // 创建下载链接
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    
    // 设置下载文件名
    const timestamp = new Date().getTime();
    link.download = `文化遗产修复_${timestamp}.png`;
    
    // 添加到DOM并触发点击
    document.body.appendChild(link);
    link.click();
    
    // 清理
    document.body.removeChild(link);
    window.URL.revokeObjectURL(url);
    
    console.log('✅ 下载成功');
    
    // 显示下载成功提示
    setTimeout(() => {
      alert('下载成功！文件已保存到您的下载文件夹。');
    }, 500);
    
  } catch (error) {
    console.error('下载失败:', error);
    // 这里可以添加错误处理，比如显示错误提示
    alert('下载失败，请重试或联系管理员。');
  } finally {
    isLoading.value = false;
    loadingMessage.value = '';
  }
};
// 组件挂载时检查后端状态
onMounted(async () => {
  console.log('🖼️ 图像修复页面已加载');
  await checkBackendConnection();
  
  // 在组件卸载时清除定时器
  onUnmounted(() => {
    clearInterval(intervalId);
    if (drawingCanvas.value) {
      const canvas = drawingCanvas.value;
      canvas.removeEventListener('mousedown', startDrawing);
      canvas.removeEventListener('mousemove', draw);
      canvas.removeEventListener('mouseup', stopDrawing);
      canvas.removeEventListener('mouseleave', stopDrawing);
      canvas.removeEventListener('touchstart', startDrawingTouch);
      canvas.removeEventListener('touchmove', drawTouch);
      canvas.removeEventListener('touchend', stopDrawing);
    }
  });
});
</script>
<style scoped>
.system-container {
  background: linear-gradient(135deg, #0a1929 0%, #1a3a5f 100%);
  color: #e0f7ff;
  min-height: 100vh;
  font-family: 'Microsoft YaHei', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  padding: 0;
}
.system-header {
  background: linear-gradient(90deg, #1a3a5f 0%, #2a5a8f 100%);
  padding: 25px 0;
  margin-bottom: 30px;
  border-bottom: 3px solid #00f0ff;
  box-shadow: 0 4px 20px rgba(0, 240, 255, 0.2);
  position: relative;
  text-align: center;
}
.system-header h1 {
  margin: 0;
  font-size: 2.8rem;
  font-weight: 700;
  text-shadow: 0 0 20px rgba(0, 240, 255, 0.8), 0 0 30px rgba(0, 240, 255, 0.6);
  background: linear-gradient(90deg, #00f0ff, #00ff88, #00f0ff);
  background-size: 200% auto;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: shimmer 3s ease-in-out infinite;
}
@keyframes shimmer {
  0%, 100% { background-position: 0% center; }
  50% { background-position: 200% center; }
}
.connection-status {
  position: absolute;
  top: 20px;
  right: 30px;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}
.connection-status.connected {
  background: linear-gradient(135deg, #00ff88, #00cc66);
  color: #003311;
}
.connection-status.disconnected {
  background: linear-gradient(135deg, #ff4444, #cc0000);
  color: white;
}
.connection-status.checking {
  background: linear-gradient(135deg, #ffaa00, #ff8800);
  color: #332200;
}
.main-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 25px 40px;
}
.original-image-section {
  margin-bottom: 40px;
}
.section-border {
  border: 2px solid rgba(0, 240, 255, 0.3);
  border-radius: 15px;
  background: rgba(16, 32, 64, 0.7);
  backdrop-filter: blur(15px);
  box-shadow: 0 8px 32px rgba(0, 240, 255, 0.15);
  overflow: hidden;
  transition: all 0.3s ease;
}
.section-border:hover {
  border-color: rgba(0, 240, 255, 0.5);
  box-shadow: 0 12px 40px rgba(0, 240, 255, 0.25);
}
.image-upload-area {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 350px;
  padding: 40px;
}
.upload-prompt {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #00f0ff;
  padding: 70px 50px;
  border: 3px dashed rgba(0, 240, 255, 0.4);
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
  background: rgba(0, 240, 255, 0.05);
}
.upload-prompt:hover {
  background: rgba(0, 240, 255, 0.1);
  border-color: #00f0ff;
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 240, 255, 0.3);
}
.upload-prompt i {
  font-size: 5rem;
  margin-bottom: 25px;
  opacity: 0.9;
  text-shadow: 0 0 15px rgba(0, 240, 255, 0.6);
}
.upload-prompt p {
  margin: 0;
  font-size: 1.3rem;
  font-weight: 500;
}
.file-input {
  display: none;
}
.image-editor {
  position: relative;
  min-height: 450px;
  padding: 35px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 10px;
  margin: 20px;
}
.original-image {
  max-width: 100%;
  max-height: 600px;
  border: 2px solid rgba(0, 240, 255, 0.4);
  border-radius: 8px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
  transition: all 0.3s ease;
  display: block;
}
.original-image:hover {
  border-color: rgba(0, 240, 255, 0.7);
  box-shadow: 0 12px 35px rgba(0, 240, 255, 0.3);
}
.drawing-layer {
  position: absolute;
  /* 修改：使用相同的定位方式，确保完全重叠 */
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  cursor: crosshair;
  border: 2px dashed rgba(255, 255, 255, 0.5);
  background: transparent;
  border-radius: 8px;
  mix-blend-mode: overlay;
  /* 移除默认的margin和padding */
  margin: 0;
  padding: 0;
}
.toolbar {
  display: flex;
  align-items: center;
  padding: 20px 35px;
  background: linear-gradient(90deg, rgba(10, 25, 47, 0.9), rgba(16, 42, 67, 0.9));
  border-top: 2px solid rgba(0, 240, 255, 0.3);
  gap: 20px;
  flex-wrap: wrap;
}
.tool-btn {
  background: rgba(0, 240, 255, 0.1);
  border: 2px solid rgba(0, 240, 255, 0.3);
  color: #00f0ff;
  padding: 12px 20px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 8px;
}
.tool-btn:hover {
  background: rgba(0, 240, 255, 0.2);
  border-color: #00f0ff;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 240, 255, 0.3);
}
.tool-btn.active {
  background: #00f0ff;
  color: #0a1929;
  border-color: #00f0ff;
  box-shadow: 0 0 20px rgba(0, 240, 255, 0.7);
  transform: translateY(-2px);
}
.brush-size {
  display: flex;
  align-items: center;
  gap: 15px;
  color: #00f0ff;
  font-size: 1rem;
  font-weight: 500;
  background: rgba(0, 240, 255, 0.1);
  padding: 10px 20px;
  border-radius: 8px;
  border: 1px solid rgba(0, 240, 255, 0.2);
}
.brush-label {
  white-space: nowrap;
}
.size-slider {
  width: 140px;
  background: rgba(0, 240, 255, 0.1);
  border-radius: 10px;
  accent-color: #00f0ff;
  cursor: pointer;
}
.size-slider::-webkit-slider-thumb {
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #00f0ff;
  cursor: pointer;
  box-shadow: 0 0 10px rgba(0, 240, 255, 0.8);
}
.size-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #00f0ff;
  cursor: pointer;
  border: none;
  box-shadow: 0 0 10px rgba(0, 240, 255, 0.8);
}
/* 模型选择器样式 */
.model-selector, .size-selector {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #00f0ff;
  font-size: 1rem;
  font-weight: 500;
  background: rgba(0, 240, 255, 0.1);
  padding: 10px 15px;
  border-radius: 8px;
  border: 1px solid rgba(0, 240, 255, 0.2);
}
.model-dropdown, .size-dropdown {
  background: rgba(16, 32, 64, 0.8);
  border: 1px solid rgba(0, 240, 255, 0.4);
  color: #00f0ff;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
}
.model-dropdown:hover, .size-dropdown:hover {
  border-color: #00f0ff;
}
.repair-btn {
  margin-left: auto;
  background: linear-gradient(135deg, #00ff66, #00cc44, #00ff66);
  background-size: 200% auto;
  border: none;
  color: #003311;
  padding: 14px 28px;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1.1rem;
  min-width: 160px;
  display: flex;
  align-items: center;
  gap: 10px;
  animation: shimmer 2s ease-in-out infinite;
}
.repair-btn:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 255, 102, 0.5);
  background-position: right center;
}
.repair-btn:disabled {
  background: #555;
  color: #999;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
  animation: none;
}
.results-section, .instructions-section {
  margin-bottom: 50px;
}
.section-title {
  border-bottom: 2px solid rgba(0, 240, 255, 0.4);
  padding-bottom: 18px;
  margin-bottom: 30px;
  font-size: 1.8rem;
  color: #00f0ff;
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 600;
}
.section-title i {
  text-shadow: 0 0 10px rgba(0, 240, 255, 0.7);
}
.results-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 35px;
}
.result-item {
  border: 2px solid rgba(0, 240, 255, 0.3);
  border-radius: 12px;
  background: rgba(16, 32, 64, 0.7);
  backdrop-filter: blur(10px);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
}
.result-item:hover {
  border-color: rgba(0, 240, 255, 0.6);
  box-shadow: 0 10px 30px rgba(0, 240, 255, 0.2);
  transform: translateY(-5px);
}
.result-content {
  padding: 25px;
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 350px;
  background: rgba(0, 0, 0, 0.2);
}
/* 修改结果图片样式：取消尺寸压缩，显示原图大小 */
.result-image {
  width: auto;
  height: auto;
  max-width: none;
  max-height: none;
  object-fit: contain;
  border-radius: 8px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
  transition: all 0.3s ease;
}
.result-image:hover {
  transform: scale(1.02);
  box-shadow: 0 8px 25px rgba(0, 240, 255, 0.3);
}
.result-label {
  background: linear-gradient(90deg, rgba(0, 240, 255, 0.15), rgba(0, 255, 136, 0.15));
  color: #00f0ff;
  padding: 16px;
  text-align: center;
  border-top: 2px solid rgba(0, 240, 255, 0.3);
  font-weight: 700;
  font-size: 1.1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}
.no-result {
  color: #88aabb;
  text-align: center;
  padding: 50px 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}
.no-result i {
  font-size: 3.5rem;
  opacity: 0.7;
  text-shadow: 0 0 10px rgba(136, 170, 187, 0.5);
}
.no-result p {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 500;
}
.download-btn {
  background: linear-gradient(135deg, #00f0ff, #0099ff);
  border: none;
  color: #003366;
  padding: 12px 24px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 20px;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1rem;
  box-shadow: 0 4px 15px rgba(0, 240, 255, 0.3);
}
.download-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 240, 255, 0.5);
  background: linear-gradient(135deg, #00ffff, #00aaff);
}
.download-btn:disabled {
  background: #666;
  color: #999;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}
.instructions-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}
.instruction-item {
  background: rgba(16, 32, 64, 0.6);
  border: 1px solid rgba(0, 240, 255, 0.2);
  border-radius: 10px;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 15px;
  transition: all 0.3s ease;
}
.instruction-item:hover {
  border-color: rgba(0, 240, 255, 0.5);
  background: rgba(16, 32, 64, 0.8);
  transform: translateX(5px);
}
.instruction-item i {
  color: #00f0ff;
  font-size: 1.5rem;
  width: 30px;
  text-align: center;
}
.instruction-item span {
  color: #e0f7ff;
  font-size: 1rem;
  font-weight: 500;
}
.loading-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(5, 20, 39, 0.95);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  backdrop-filter: blur(10px);
}
.loading-content {
  text-align: center;
  color: #00f0ff;
  background: rgba(10, 25, 47, 0.95);
  padding: 50px;
  border-radius: 15px;
  border: 2px solid rgba(0, 240, 255, 0.4);
  box-shadow: 0 0 40px rgba(0, 240, 255, 0.4);
  max-width: 500px;
  width: 90%;
}
.spinner {
  width: 70px;
  height: 70px;
  border: 4px solid rgba(0, 240, 255, 0.3);
  border-top: 4px solid #00f0ff;
  border-radius: 50%;
  animation: spin 1.2s linear infinite;
  margin: 0 auto 30px;
}
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
.loading-text {
  margin: 0 0 15px 0;
  font-size: 1.4rem;
  font-weight: 600;
  text-shadow: 0 0 10px rgba(0, 240, 255, 0.7);
}
.loading-subtext {
  margin: 0;
  font-size: 1rem;
  color: #88aabb;
  opacity: 0.8;
}
.debug-panel {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.8);
  border: 1px solid #00f0ff;
  border-radius: 8px;
  padding: 15px;
  color: #00f0ff;
  font-size: 0.9rem;
  max-width: 300px;
  z-index: 100;
}
.debug-panel h3 {
  margin: 0 0 10px 0;
  color: #00f0ff;
  font-size: 1rem;
}
.debug-info p {
  margin: 5px 0;
  font-family: monospace;
}
.debug-toggle {
  background: rgba(0, 240, 255, 0.2);
  border: 1px solid #00f0ff;
  color: #00f0ff;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.8rem;
  margin-top: 10px;
}
.debug-toggle:hover {
  background: rgba(0, 240, 255, 0.3);
}
/* 响应式设计 */
@media (max-width: 1024px) {
  .system-header h1 {
    font-size: 2.2rem;
  }
  .main-content {
    padding: 0 20px 30px;
  }
  .results-grid {
    gap: 25px;
  }
}
@media (max-width: 768px) {
  .system-header {
    padding: 20px 0;
  }
  .system-header h1 {
    font-size: 1.8rem;
    padding: 0 60px;
  }
  .connection-status {
    position: static;
    display: inline-block;
    margin-top: 10px;
  }
  .main-content {
    padding: 0 15px 25px;
  }
  .results-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  .toolbar {
    flex-direction: column;
    align-items: stretch;
    gap: 15px;
  }
  .repair-btn {
    margin-left: 0;
    width: 100%;
    justify-content: center;
  }
  .image-editor {
    padding: 20px;
    margin: 15px;
  }
  .drawing-layer {
    top: 20px;
    left: 20px;
  }
  .instructions-content {
    grid-template-columns: 1fr;
  }
}
@media (max-width: 480px) {
  .system-header h1 {
    font-size: 1.5rem;
    padding: 0 20px;
  }
  .upload-prompt {
    padding: 40px 25px;
  }
  .upload-prompt i {
    font-size: 3.5rem;
  }
  .upload-prompt p {
    font-size: 1.1rem;
  }
  .toolbar {
    padding: 15px 20px;
  }
  .tool-btn, .repair-btn {
    padding: 10px 15px;
    font-size: 0.9rem;
  }
  .section-title {
    font-size: 1.5rem;
  }
  .loading-content {
    padding: 30px 20px;
  }
  .loading-text {
    font-size: 1.2rem;
  }
}
</style>
