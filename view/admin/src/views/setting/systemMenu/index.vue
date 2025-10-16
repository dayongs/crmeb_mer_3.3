<template>
  <div class="divBox">
    <el-card>
      <div class="mb20">
        <el-button size="small" type="primary" @click="onAdd(0)"
          >添加菜单</el-button
        >
        <el-button plain size="small" @click="toggleExpandAll"
          >展开/收起</el-button
        >
      </div>
      <el-table
        v-loading="listLoading"
        v-if="refreshTable"
        :data="tableData.data"
        size="small"
        row-key="menu_id"
        highlight-current-row
        :default-expand-all="isExpandAll"
        lazy
        :load="handleLazyLoadChildren"
        :tree-props="{ children: isExpandAll ? 'children' : 'vb732', hasChildren: 'children' }"
      >
        <!-- 必须使用懒加载加载展开的数据，否则数据量过大时会卡顿 -->
        <!-- children 指向一个不存在的属性，以免 table 不使用懒加载，直接使用 children 的数据 -->
        <!-- hasChildren 指向 children，原始数据中拥有 children 属性数据才能进行展开 -->

        <el-table-column label="菜单名称" min-width="200">
          <template slot-scope="scope">
            <span>{{
              scope.row.menu_name + "  [ " + scope.row.menu_id + "  ]"
            }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="route" label="菜单地址" min-width="150" />
        <el-table-column label="菜单图标" min-width="120">
          <template slot-scope="scope">
            <div class="listPic">
              <i
                :class="'el-icon-' + scope.row.icon"
                style="font-size: 20px;"
              />
            </div>
          </template>
        </el-table-column>
        <el-table-column prop="create_time" label="创建时间" min-width="150" />
        <el-table-column label="操作" min-width="120" fixed="right">
          <template slot-scope="scope">
            <el-button
              type="text"
              size="small"
              :disabled="isChecked"
              @click="onAdd(scope.row.menu_id)"
              >添加子菜单</el-button
            >
            <el-button
              type="text"
              size="small"
              @click="onEdit(scope.row.menu_id)"
              >编辑</el-button
            >
            <el-button
              type="text"
              size="small"
              @click="handleDelete(scope.row.menu_id, scope.$index)"
              >删除</el-button
            >
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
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
import {
  menuListApi,
  menuCreateApi,
  menuUpdateApi,
  menuDeleteApi
} from "@/api/system";
export default {
  name: "Menu",
  data() {
    return {
      isChecked: false,
      listLoading: true,
      // 是否展开，默认全部折叠
      isExpandAll: false,
      // 重新渲染表格状态
      tableHeight: 0,
      refreshTable: true,
      tableData: {
        data: [],
        total: 0
      },
      tableFrom: {
        page: 1,
        limit: 20
      }
    };
  },
  mounted() {
    this.getList();
  },
  methods: {
    handleLazyLoadChildren(row, treeNode, resolve) {
      resolve(row.children);
    },
    // 列表
    getList() {
      this.listLoading = true;
      menuListApi(this.tableFrom)
        .then(res => {
          this.tableData.data = res.data.list;
          this.tableData.total = res.data.count;
          this.listLoading = false;
        })
        .catch(res => {
          this.listLoading = false;
          this.$message.error(res.message);
        });
    },
    pageChange(page) {
      this.tableData.page = page;
      this.getList();
    },
    handleSizeChange(val) {
      this.tableData.limit = val;
      this.getList();
    },
    /** 展开/折叠操作 */
    toggleExpandAll() {
      this.refreshTable = false;
      this.isExpandAll = !this.isExpandAll;
      this.$nextTick(() => {
        this.refreshTable = true;
      });
    },
    // 添加
    onAdd(id) {
      const config = {};
      if (Number(id) > 0) config.formData = { pid: id };
      this.$modalForm(menuCreateApi(), config).then(() => {
        this.getList();
        this.$store.dispatch("user/getMenus");
      });
    },
    // 编辑
    onEdit(id) {
      this.$modalForm(menuUpdateApi(id)).then(() => {
        this.getList();
        this.$store.dispatch("user/getMenus");
      });
    },
    // 删除
    handleDelete(id, idx) {
      this.$modalSure("删除菜单吗").then(() => {
        menuDeleteApi(id)
          .then(({ message }) => {
            this.$message.success(message);
            this.getList();
          })
          .catch(({ message }) => {
            this.$message.error(message);
          });
      });
    }
  }
};
</script>

<style scoped lang="scss">
// use_form.scss;
</style>
