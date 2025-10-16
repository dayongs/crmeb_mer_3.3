<template>
	<view :style="viewColor">
		<view class='evaluate-list'>
			<div class="evaluate-header">
				<view class='generalComment acea-row row-between-wrapper'>
					<view class='acea-row row-middle'>
						<view class='evaluate'>评分</view>
						<view class="star-box">
							<view class="star">
								<view class="star-active" :class="'star'+keyColor" :style="'width:'+replyData.star+';background-image: url('+domain+'/static/diy/score1'+keyColor+'.png)'"></view>
							</view>
						</view>
					</view>
					<view><text class='t-color'>{{replyData.rate}}</text>好评率</view>
				</view>
				<view class='nav acea-row row-middle' v-if="replyData.stat">
					<view class='item' :class='type=="count" ? "t-color":""' @click='changeType("count")'>全部({{replyData.stat.count}})</view>
					<view class='item' :class='type=="best" ? "t-color":""' @click='changeType("best")'>好评({{replyData.stat.best}})</view>
					<view class='item' :class='type=="middle" ? "t-color":""' @click='changeType("middle")'>中评({{replyData.stat.middle}})</view>
					<view class='item' :class='type=="negative" ? "t-color":""' @click='changeType("negative")'>差评({{replyData.stat.negative}})</view>
				</view>
			</div>
			<userEvaluation :reply="reply" :isEvaluation="true"></userEvaluation>
			<view class='loadingicon acea-row row-center-wrapper' v-if="reply.length > 0">
				<text class='loading iconfont icon-jiazai' :hidden='loading==false'></text>{{loadTitle}}
			</view>
		</view>
		<view v-if="reply.length == 0">
			<emptyPage title="暂无评论~" :noImage="`${domain}/static/images/no_commen.png`"></emptyPage>
		</view>
	</view>
</template>

<script>
	// +----------------------------------------------------------------------
	// | CRMEB [ CRMEB赋能开发者，助力企业发展 ]
	// +----------------------------------------------------------------------
	// | Copyright (c) 2016~2024 https://www.crmeb.com All rights reserved.
	// +----------------------------------------------------------------------
	// | Licensed CRMEB并不是自由软件，未经许可不能去掉CRMEB相关版权
	// +----------------------------------------------------------------------
	// | Author: CRMEB Team <admin@crmeb.com>
	// +----------------------------------------------------------------------
	import { getReplyList } from '@/api/store.js';
	import userEvaluation from '@/components/userEvaluation';
	import { mapGetters } from "vuex";
	import { HTTP_REQUEST_URL } from '@/config/app';
	import emptyPage from '@/components/emptyPage.vue';
	export default {
		components: {
			userEvaluation,
			emptyPage
		},
		computed: mapGetters(['viewColor','keyColor']),
		data() {
			return {
				domain: HTTP_REQUEST_URL,
				replyData: {},
				product_id: 0,
				reply: [],
				type: "count",
				loading: false,
				loadend: false,
				loadTitle: '加载更多',
				page: 1,
				limit: 20
			};
		},
		/**
		 * 生命周期函数--监听页面加载
		 */
		onLoad: function(options) {
			let that = this;
			if (!options.product_id) return that.$util.Tips({
				title: '缺少参数'
			}, {
				tab: 3,
				url: 1
			});
			that.product_id = options.product_id;
		},
		onShow: function() {
			this.getProductReplyList();
		},
		methods: {
			/**
			 * 分页获取评论
			 */
			getProductReplyList: function() {
				let that = this;
				if (that.loadend) return;
				if (that.loading) return;
				that.loading = true;
				that.loadTitle = '';
				getReplyList(that.product_id, {
					page: that.page,
					limit: that.limit,
					type: that.type,
				}).then(res => {
					let list = res.data.list,
						loadend = list.length < that.limit;
					that.reply = that.$util.SplitArray(list, that.reply);
					that.$set(that,'reply',that.reply);
					that.$set(that,'replyData',res.data)
					that.loading = false;
					that.loadend = loadend;
					that.loadTitle = loadend ? "😕人家是有底线的~~" : "加载更多";
					that.page = that.page + 1;
				}).catch(err => {
					that.loading = false,
					that.loadTitle = '加载更多'
				});
			},
			/*
			 * 点击事件切换
			 * */
			changeType: function(e) {
				let type = e
				if (type == this.type) return;
				this.type = type;
				this.page = 1;
				this.loadend = false;
				this.$set(this,'reply',[]);
				this.getProductReplyList();
			}
		},
		/**
		 * 页面上拉触底事件的处理函数
		 */
		onReachBottom: function() {
			this.getProductReplyList();
		},
		// 滚动监听
		onPageScroll(e) {},
	}
</script>

<style lang="scss">
	.evaluate-header{border-radius: 0 0 24rpx 24rpx;background: #ffffff;}
	.evaluate-list .generalComment{height:94rpx;padding:0 30rpx;margin-top:1rpx;font-size:28rpx;color:#999999;}
	.evaluate-list .generalComment .evaluate{margin-right:7rpx;color:#282828;}
	.evaluate-list .nav{font-size:24rpx;padding:0 24rpx 30rpx 24rpx;}
	.evaluate-list .nav .item{
		display: flex; align-items: center;
		font-size:24rpx;height:54rpx;padding:0 30rpx;
		background-color:#F5F5F5;border-radius:25rpx;margin-right:17rpx;
		&.t-color{
			color: var(--view-theme);
			background-color: var(--view-minorColor);
			border: 2rpx solid var(--view-theme);
		}
	}	
	.noCommodity .pictrue{margin: 0 auto;}
	.t-color{color:var(--view-theme);}
	.star-box {
		display: flex;
		align-items: center;
		margin-left: 10rpx;
		.star {
			position: relative;
			width: 111rpx;
			height: 19rpx;
			background-size: 111rpx 19rpx;
		}
		.star-active {
			position: absolute;
			left: 0;
			top: 0;
			width: 111rpx;
			height: 19rpx;
			overflow: hidden;
			background-size: 110rpx 19rpx;
			color: 906f07;
		}
		.num {
			color: var(--view-theme);
			font-size: 24rpx;
			margin-left: 10rpx;
		}
	}	
</style>
