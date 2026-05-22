<template>
	<view class="container">
		<view class="test-page-container" v-show="isSectionsMoving">
			<homePage></homePage>
		</view>

		<view class="content">
			<view class="top-section" :class="{ 'move-up': isSectionsMoving }">
			</view>
			<view class="bottom-section" :class="{ 'move-down': isSectionsMoving }"></view>
			<view class="content-section" :class="{ 'move-down': isSectionsMoving }">
				<div class="logo"></div>
				<div class="app-name">{{ app_name }}</div>
				<div class="app-desc">{{ app_desc }}</div>
				<button class="enter-btn" @click="handleWeixinLogin">微信登录</button>
			</view>
		</view>
	</view>
</template>

<script setup>
	import {
		ref,
	} from 'vue';
	import homePage from '../home/home.vue'; // 导入 home 页面组件

	const app_name = 'U Trade!';
	const app_desc = "大学生技能交换市场";
	const isSectionsMoving = ref(false);
	
	// 微信登录处理函数
	const handleWeixinLogin = () => {
		uni.login({
			"provider": "weixin",
			"onlyAuthorize": true, 
			success: function(event){
				const {code} = event;
				// 客户端成功获取授权临时票据（code）,向业务服务器发起登录请求
				uni.request({
					url: 'https://www.example.com/loginByWeixin', // 替换为实际接口地址
					data: {
						code: event.code
					},
					success: (res) => {
						uni.setStorageSync('token', res.data.token);
						isSectionsMoving.value = true;
						setTimeout(onTransitionEnd, 750);
					},
					fail: (err) => {
						uni.showToast({
							title: '登录请求失败',
							icon: 'none'
						});
					}
				});
			},
			fail: function (err) {
				uni.showToast({
					title: '微信授权失败',
					icon: 'none'
				});
				console.error('微信登录失败:', err);
			}
		});
	};

	const onTransitionEnd = () => {
		uni.navigateTo({
			url: '/pages/login/login'
		});
	};
</script>

<style scoped>
	.container {
		position: relative;
		height: 100vh;
		width: 100%;
	}

	.test-page-container {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		z-index: 1;
	}

	.content {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		z-index: 2;
	}

	.top-section {
		height: 50%;
		background: linear-gradient(180deg, #47acf0 100%, #2196f3 100%);
		-webkit-mask-image: linear-gradient(to bottom,
				rgba(0, 0, 0, 1) 0%,
				rgba(0, 0, 0, 1) 60%,
				rgba(0, 0, 0, 0) 100%);
		mask-image: linear-gradient(to bottom,
				rgba(0, 0, 0, 1) 0%,
				rgba(0, 0, 0, 1) 60%,
				rgba(0, 0, 0, 0) 100%);
		transition: transform 1.2s ease-out;
	}

	.move-up {
		transform: translateY(-100%);
	}

	.bottom-section {
		height: 70%;
		background-color: white;
		clip-path: ellipse(131% 100% at 50% 100%);
		transform: translateY(-20%);
		transition: transform 1.2s ease-out;
	}

	.move-down {
		transform: translateY(100%);
	}

	.logo {
		width: 30%;
		aspect-ratio: 1/1;
		background-color: white;
		background-image: url('/static/U_logo.png');
		background-repeat: no-repeat;
		background-position: center;
		position: absolute;
		left: 50%;
		top: 39%;
		transform: translate(-50%, -50%);
		border-radius: 50rpx;
		box-shadow: 5rpx 8rpx 10rpx rgba(22, 22, 22, 0.1);
	}

	.content-section {
		position: absolute;
		top: 45%;
		left: 50%;
		transform: translate(-50%, -50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		width: 100%;
		transition: transform 1.4s ease-out;
	}

	.content-section.move-down {
		transform: translate(-50%, 100%);
	}

	.fade-out {
		opacity: 0;
		pointer-events: none;
	}

	.app-name {
		font-size: 75rpx;
		color: #333333;
		font-weight: bold;
		padding-top: 90%;
	}

	.app-desc {
		font-size: 32rpx;
		color: #949494;
		padding-top: 30rpx;
		padding-bottom: 50%;
	}

	.enter-btn {
		width: 40vw;
		height: 6vh;
		line-height: 6vh;
		border-radius: 60rpx;
		background: linear-gradient(90deg, #45aefd 0%, #5160ff 100%);
		color: #eeeeee;
		font-size: 36rpx;
		font-weight: 600;
		text-align: center;
		box-shadow: 0 4rpx 16rpx rgba(33, 150, 243, 0.3);
	}

	.enter-btn:active {
		transform: scale(0.98);
		box-shadow: 0 2rpx 8rpx rgba(33, 150, 243, 0.3);
	}
</style>