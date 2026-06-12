# 上下文构建器 (Context Builder)

## 描述
用户画像深度采集与管理系统。通过渐进式对话收集用户信息,生成标准化的USER.md、SOUL.md和记忆文件,为所有个性化技能提供上下文基础。支持冷启动检测、增量更新和上下文质量评估。

## 核心价值
- **统一标准**: 所有个性化技能使用相同的用户画像格式
- **渐进采集**: 不一次性问太多,根据使用场景按需收集
- **质量检测**: 评估上下文完整度,主动提示缺失的关键信息
- **增量更新**: 每次对话都是补充上下文的机会,自动识别新信息

## 适用场景
- 用户首次使用个性化技能(book-mirror、ai-body-mind-spirit等)
- USER.md/SOUL.md不存在或过于简单
- 个性化技能发现上下文不足,需要补充
- 用户主动要求"完善我的画像"
- 定期更新用户状态(月度/季度)

## 触发条件
- 任何个性化技能检测到上下文不足
- 用户提到"更新我的信息"、"完善画像"
- 记忆文件超过30天未更新
- 新用户首次使用任何个性化技能

## 系统架构

### 三层上下文模型

```
┌─────────────────────────────────────┐
│   Layer 1: 基础画像 (USER.md)       │
│   - 姓名、年龄、职业、居住地          │
│   - 联系方式、时区、语言偏好          │
│   [采集难度: 低] [稳定性: 高]        │
├─────────────────────────────────────┤
│   Layer 2: 深度画像 (SOUL.md)       │
│   - 价值观、性格特质、人生哲学        │
│   - 沟通风格、决策偏好、学习风格      │
│   [采集难度: 中] [稳定性: 中]        │
├─────────────────────────────────────┤
│   Layer 3: 动态记忆 (Memory Files)  │
│   - 近期事件、情绪状态、项目进展      │
│   - 主题相关记忆、关键人物关系        │
│   [采集难度: 高] [稳定性: 低]        │
└─────────────────────────────────────┘
```

### 上下文完整度评分

每个技能定义自己需要的最小完整度:

```python
class ContextRequirement:
    """不同技能的上下文需求"""
    
    book_mirror = {
        "min_score": 0.6,  # 至少60%完整
        "critical_fields": [
            "current_challenges",   # 当前困扰
            "key_relationships",    # 关键关系
            "recent_reflections",   # 近期反思
            "life_themes"          # 人生主题
        ]
    }
    
    ai_body_mind_spirit = {
        "min_score": 0.5,
        "critical_fields": [
            "stress_level",        # 压力水平
            "sleep_quality",       # 睡眠质量
            "practice_experience", # 练习经验
            "health_conditions"    # 健康状况
        ]
    }
    
    human3_assessment = {
        "min_score": 0.4,
        "critical_fields": [
            "career_stage",        # 职业阶段
            "life_satisfaction",   # 生活满意度
            "growth_goals"         # 成长目标
        ]
    }
```

## 核心功能模块

### 模块一: 冷启动检测

#### 快速检测流程
```python
def check_context_availability() -> dict:
    """
    检测当前上下文状态
    返回: {
        "user_md_exists": bool,
        "soul_md_exists": bool,
        "memory_freshness": int,  # 最近记忆的天数
        "overall_score": float,   # 0-1
        "missing_fields": list
    }
    """
    
    result = {
        "user_md_exists": False,
        "soul_md_exists": False,
        "memory_freshness": 999,
        "overall_score": 0.0,
        "missing_fields": []
    }
    
    # 检查USER.md
    user_md_path = get_user_md_path()
    if os.path.exists(user_md_path):
        result["user_md_exists"] = True
        content = open(user_md_path).read()
        # 检查关键字段
        required_fields = ["name", "occupation", "location"]
        for field in required_fields:
            if field not in content.lower():
                result["missing_fields"].append(f"user_md.{field}")
    
    # 检查SOUL.md
    soul_md_path = get_soul_md_path()
    if os.path.exists(soul_md_path):
        result["soul_md_exists"] = True
        content = open(soul_md_path).read()
        required_fields = ["values", "communication_style"]
        for field in required_fields:
            if field not in content.lower():
                result["missing_fields"].append(f"soul_md.{field}")
    
    # 检查记忆新鲜度
    memory_dir = get_memory_dir()
    if os.path.exists(memory_dir):
        memory_files = sorted(Path(memory_dir).glob("*.md"), reverse=True)
        if memory_files:
            latest = memory_files[0]
            days_ago = (datetime.now() - datetime.fromtimestamp(latest.stat().st_mtime)).days
            result["memory_freshness"] = days_ago
    
    # 计算总分
    score = 0.0
    if result["user_md_exists"]:
        score += 0.3
    if result["soul_md_exists"]:
        score += 0.3
    if result["memory_freshness"] < 7:
        score += 0.4
    elif result["memory_freshness"] < 30:
        score += 0.2
    
    result["overall_score"] = score
    return result
```

#### 检测结果处理
```markdown
根据检测结果,采取不同策略:

**Score < 0.3 (严重不足)**
→ 触发完整画像采集流程(5-7分钟)

**0.3 ≤ Score < 0.6 (部分缺失)**
→ 增量补充缺失字段(2-3分钟)

**Score ≥ 0.6 (基本完整)**
→ 跳过采集,直接执行主技能
```

---

### 模块二: 渐进式采集

#### 设计原则
1. **场景驱动**: 根据即将使用的技能,优先采集最相关的信息
2. **最小负担**: 每次只问3-5个核心问题
3. **自然对话**: 避免表格式的审问,融入对话流
4. **即时回报**: 收集后立即使用,让用户看到价值

#### 场景化采集清单

##### 场景A: Book Mirror使用前
```markdown
## 必需信息 (优先级: 高)

### 1. 当前困扰/挑战
**问题**: "最近有什么问题或困扰是你特别想解决的吗?"
**目的**: 匹配书籍章节与现实困境
**示例回答**: 
- "工作压力大,想找到平衡方法"
- "和伴侣的关系有些紧张"
- "对未来职业方向迷茫"

### 2. 关键关系人
**问题**: "你生活中最重要的人有谁?(可以是家人、朋友、同事)"
**目的**: 在书籍镜像分析时引用真实人物
**示例回答**:
- "妻子小雅,结婚5年"
- "创业合伙人Alex"
- "父亲,关系比较紧张"

### 3. 近期重要事件
**问题**: "最近3个月发生了什么重要的事吗?"
**目的**: 建立时间线,映射书籍内容
**示例回答**:
- "刚换工作,还在适应期"
- "父亲住院了,让我开始思考健康问题"
- "公司融资成功,但压力更大了"

## 次要信息 (优先级: 中)

### 4. 阅读偏好
**问题**: "你平时喜欢读什么类型的书?"
**目的**: 调整分析风格和深度

### 5. 知识背景
**问题**: "你对[书籍主题]有多少了解?"
**目的**: 调整概念解释的详细程度
```

##### 场景B: AI Body-Mind-Spirit使用前
```markdown
## 必需信息 (优先级: 高)

### 1. 健康状况
**问题**: "你目前的身体状况如何?有没有什么慢性病或不适?"
**目的**: 确保练习安全,避免禁忌症
**示例回答**:
- "总体健康,但经常失眠"
- "有轻度焦虑,在看心理医生"
- "腰椎不好,不能久坐"

### 2. 练习经验
**问题**: "你之前尝试过冥想、瑜伽或其他身心灵练习吗?"
**目的**: 确定起点,避免过于基础或过于高深
**示例回答**:
- "完全没试过"
- "试过几次冥想,但总是走神"
- "练瑜伽3年了"

### 3. 时间可用性
**问题**: "你每天大概能投入多少时间练习?"
**目的**: 设计符合现实的计划
**示例回答**:
- "10-15分钟"
- "30分钟左右"
- "时间不固定,看情况"

### 4. 核心目标
**问题**: "你最想通过练习达到什么效果?"
**目的**: 定制练习方向
**示例回答**:
- "改善睡眠"
- "减压放松"
- "提升专注力"

## 次要信息 (优先级: 中)

### 5. 作息时间
**问题**: "你通常什么时候起床和睡觉?"
**目的**: 推荐最佳练习时间
```

##### 场景C: Human3.0评估使用前
```markdown
## 必需信息 (优先级: 高)

### 1. 职业状态
**问题**: "你现在做什么工作?做了多久?"
**目的**: 评估事业象限
**示例回答**:
- "产品经理,做了5年"
- "自由职业,刚转型"
- "创业中,2年"

### 2. 生活满意度
**问题**: "如果给现在的生活打分(1-10),你会打几分?为什么?"
**目的**: 快速定位整体状态
**示例回答**:
- "6分,工作还行但感觉缺了点什么"
- "4分,压力太大,快撑不住了"

### 3. 成长痛点
**问题**: "你觉得目前最大的阻碍是什么?"
**目的**: 确定评估重点
**示例回答**:
- "不知道自己想要什么"
- "知道要做什么但做不到"
- "做到了但不快乐"

## Human3.0会自己补充
Human3.0评估本身就是深度采集过程,所以前置采集可以更轻量
```

---

### 模块三: 标准化输出

#### USER.md 标准模板
```markdown
# USER.md - 用户基本信息

## 个人概况
- **姓名**: [名字或昵称]
- **年龄**: [年龄段或具体年龄]
- **职业**: [当前职业/身份]
- **居住地**: [城市/地区]
- **时区**: [时区,如 UTC+8]

## 联系方式
- **邮箱**: [如愿意提供]
- **其他**: [其他联系方式]

## 语言偏好
- **主要语言**: [中文/英文/其他]
- **沟通风格**: [简洁/详细/随意/正式]

## 当前状态 (动态更新)
- **主要困扰**: [当前最想解决的问题]
- **关键关系**: [重要人物及其关系]
- **近期事件**: [最近3个月的重要事件]

## 背景信息
_随着时间记录你的项目、喜好和关注点_

---
最后更新: YYYY-MM-DD
```

#### SOUL.md 标准模板
```markdown
# SOUL.md - 个人价值观与性格

## 身份认同
- **自我定位**: [如何看待自己]
- **人生阶段**: [学生/职场新人/中层/资深/转型期/...]

## 核心价值观
- **最重要的价值**: [如自由、成长、家庭、贡献...]
- **不可妥协的原则**: [底线和边界]

## 性格特质
- **优势**: [你的强项]
- **盲点**: [需要觉察的弱点]
- **决策风格**: [理性分析/直觉主导/寻求建议/...]

## 沟通偏好
- **喜欢的沟通方式**: [直接/委婉/数据驱动/故事化]
- **讨厌的沟通方式**: [说教/模糊/过度细节/...]

## 成长记录
这份文件会随着我的成长不断演变。

---
最后更新: YYYY-MM-DD
```

#### 记忆文件结构
```
memory/
├── 2026-06-03.md  # 每日笔记
├── 2026-06-02.md
└── ...

# 每个记忆文件格式:
# 日期: 2026-06-03
# 
# ## 关键事件
# - [事件描述]
# 
# ## 情绪状态
# - [情绪记录]
# 
# ## 反思与洞察
# - [深度思考]
```

---

### 模块四: 增量更新机制

#### 自动识别新信息
```python
def extract_new_context_from_conversation(
    conversation: str, 
    current_user_md: str,
    current_soul_md: str
) -> dict:
    """
    从对话中自动提取新的上下文信息
    
    返回: {
        "new_facts": list,        # 新的事实
        "updates": dict,          # 需要更新的字段
        "conflicts": list,        # 与现有信息冲突的地方
        "suggested_updates": list # 建议用户确认的更新
    }
    """
    
    prompt = f"""
    你是一位细心的助手,负责从对话中识别用户的新信息。
    
    ## 当前用户画像
    USER.md:
    {current_user_md}
    
    SOUL.md:
    {current_soul_md}
    
    ## 最新对话
    {conversation}
    
    ## 任务
    从对话中提取以下类型的新信息:
    1. **新事实**: 之前不知道的事实(如"我刚换了工作")
    2. **状态变化**: 状态的改变(如"我现在压力很大"但之前画像显示压力适中)
    3. **关系更新**: 新的人物或关系变化
    4. **偏好变化**: 新的喜好或厌恶
    5. **冲突信息**: 与现有画像矛盾的信息
    
    以JSON格式输出。
    """
    
    # 调用AI提取...
    return result
```

#### 智能更新提示
```markdown
## 对话结束时,提示用户确认新信息

"我注意到你提到[新信息],想更新到你的个人档案吗?

可选操作:
1. ✅ 确认更新 - 我会自动更新USER.md
2. ✏️ 修改后更新 - 你可以编辑内容
3. ⏭️ 暂不更新 - 这次先不记

你选择哪个?"
```

---

## 与其他技能的集成方式

### 集成模式一: 前置检查(推荐)

```python
# 在任何个性化技能的开头

def execute_personalized_skill(user_input, skill_name):
    # 1. 检查上下文
    context_status = check_context_availability()
    
    # 2. 获取该技能的最小需求
    requirement = ContextRequirement.get(skill_name)
    
    # 3. 判断是否需要采集
    if context_status["overall_score"] < requirement["min_score"]:
        # 触发渐进式采集
        collect_context(
            skill_name=skill_name,
            missing_fields=context_status["missing_fields"],
            critical_fields=requirement["critical_fields"]
        )
    
    # 4. 执行主技能
    return execute_skill(user_input)
```

### 集成模式二: Human3作为深度采集器

```markdown
Human3.0评估本身就是深度的上下文采集过程:

**评估结束后的动作**:
1. 生成评估报告
2. **自动生成/更新USER.md和SOUL.md**
3. 创建记忆文件(记录这次评估的关键洞察)

**输出示例**:

```markdown
## 评估完成!

你的元类型: [动态名称]
[完整评估报告...]

---

### 📝 我已为你更新了个人档案

**USER.md 更新**:
- 当前阶段: [基于评估结果]
- 主要困扰: [核心问题]
- 关键关系: [识别到的关系模式]

**SOUL.md 更新**:
- 价值观优先级: [四象限排序]
- 决策风格: [基于评估]
- 成长方向: [下一阶段目标]

这些信息将帮助其他个性化技能更好地为你服务!
```
```

### 集成模式三: 技能内嵌轻量检查

```markdown
对于不想依赖外部技能的场景,可以在技能内部实现轻量检查:

**Book Mirror内部的冷启动处理**:

```python
def book_mirror_intro():
    # 快速检查
    if not os.path.exists("USER.md"):
        print("""
        📚 Book Mirror: 个性化书籍解读
        
        为了给你最贴合的个性化分析,我需要了解一点你的背景。
        只需要3个问题,很快!
        """)
        
        # 问3个核心问题
        challenges = input("1. 最近有什么困扰或想解决的问题吗?")
        relationships = input("2. 生活中最重要的人有谁?")
        recent_events = input("3. 最近3个月有什么重要事件?")
        
        # 生成临时上下文
        temp_context = f"""
        用户背景:
        - 当前困扰: {challenges}
        - 关键关系: {relationships}
        - 近期事件: {recent_events}
        """
        
        return temp_context
    
    # 正常流程...
```
```

---

## 执行流程示例

### 示例1: 新用户首次使用Book Mirror

```markdown
用户: "帮我个性化解读《原子习惯》"

AI: 
[检测到USER.md不存在]

📚 **Book Mirror: 个性化书籍解读**

我注意到这是你第一次使用个性化技能。为了给《原子习惯》最贴合你人生的解读,我需要了解一点你的背景。

只需要3个问题,大约2分钟:

**问题1/3**: 最近有什么困扰或想解决的问题吗?
(比如:工作效率低、习惯难养成、拖延症...)

用户: "我总是定了目标但坚持不下来,想培养运动的习惯但总是三天打鱼"

AI: 
收到!这正是《原子习惯》能帮你的。

**问题2/3**: 你生活中最重要的人有谁?
(可以是家人、朋友、同事,提到关系即可)

用户: "老婆,结婚3年;还有我创业合伙人Alex"

AI:
好的,记下了。

**问题3/3**: 最近3个月有什么重要事件吗?
(工作变动、生活变化、重要决定等)

用户: "公司刚融资成功,压力更大了,没时间运动"

AI:
完美!我现在对你的情况有了解了。

[自动生成USER.md]

正在为你生成《原子习惯》的个性化镜像分析...

[开始正常Book Mirror流程]
```

### 示例2: 老用户使用AI Body-Mind-Spirit

```markdown
用户: "我想开始冥想"

AI:
[检测到USER.md存在,但缺少健康信息]

🧘 **AI身心灵助手**

我看到你的档案,知道你是一位创业者,工作压力较大。

为了给你设计最合适的冥想计划,我想补充了解一点:

**健康检查**: 你目前有没有以下情况?
- 睡眠问题(失眠/早醒/睡不醒)
- 焦虑或抑郁倾向
- 身体不适(腰痛/颈椎病等)
- 其他需要特别注意的

用户: "睡眠不太好,经常失眠,有点焦虑"

AI:
收到。这很重要,我会设计针对性的练习。

[更新USER.md,添加健康信息]

根据你的情况:创业压力 + 失眠 + 轻度焦虑
我推荐从**睡前呼吸冥想**开始...

[继续生成计划]
```

---

## 技术实现

### 核心脚本框架

```python
import os
import json
from datetime import datetime
from pathlib import Path

class ContextBuilder:
    def __init__(self, user_id: str = "default"):
        self.user_id = user_id
        self.base_path = Path(f"~/.config/opencode/{user_id}").expanduser()
        self.user_md_path = self.base_path / "USER.md"
        self.soul_md_path = self.base_path / "SOUL.md"
        self.memory_dir = self.base_path / "memory"
    
    def check_availability(self) -> dict:
        """检测上下文可用性"""
        return {
            "user_md_exists": self.user_md_path.exists(),
            "soul_md_exists": self.soul_md_path.exists(),
            "memory_freshness": self._get_memory_freshness(),
            "overall_score": self._calculate_score()
        }
    
    def collect_minimal(self, skill_name: str) -> dict:
        """为特定技能收集最小必要信息"""
        requirement = self._get_requirement(skill_name)
        
        # 生成采集问题
        questions = self._generate_questions(requirement)
        
        # 这里可以集成对话界面...
        return questions
    
    def update_user_md(self, updates: dict) -> None:
        """更新USER.md"""
        if self.user_md_path.exists():
            content = self.user_md_path.read_text()
        else:
            content = self._get_template("USER.md")
        
        # 应用更新
        for key, value in updates.items():
            content = self._update_field(content, key, value)
        
        self.user_md_path.write_text(content)
    
    def create_memory_entry(self, content: str) -> None:
        """创建记忆条目"""
        self.memory_dir.mkdir(parents=True, exist_ok=True)
        today = datetime.now().strftime("%Y-%m-%d")
        memory_path = self.memory_dir / f"{today}.md"
        
        # 追加或创建
        if memory_path.exists():
            existing = memory_path.read_text()
            memory_path.write_text(existing + "\n\n" + content)
        else:
            memory_path.write_text(f"# {today}\n\n{content}")
    
    def _calculate_score(self) -> float:
        """计算上下文完整度"""
        score = 0.0
        
        if self.user_md_path.exists():
            score += 0.3
            # 检查关键字段...
        
        if self.soul_md_path.exists():
            score += 0.3
        
        freshness = self._get_memory_freshness()
        if freshness < 7:
            score += 0.4
        elif freshness < 30:
            score += 0.2
        
        return score
    
    def _get_memory_freshness(self) -> int:
        """获取最近记忆的天数"""
        if not self.memory_dir.exists():
            return 999
        
        memory_files = sorted(self.memory_dir.glob("*.md"), reverse=True)
        if not memory_files:
            return 999
        
        latest = memory_files[0]
        stat = latest.stat()
        mtime = datetime.fromtimestamp(stat.st_mtime)
        days_ago = (datetime.now() - mtime).days
        
        return days_ago
```

---

## 反模式(禁止行为)

- ❌ **一次性问太多** - 避免20个问题的表格式采集
- ❌ **脱离场景采集** - 不应该在用户要用book-mirror时问健康问题
- ❌ **强制采集** - 用户可以跳过,用默认值或更低质量的个性化
- ❌ **从不更新** - 画像会过时,需要定期更新机制
- ❌ **忽略隐私** - 敏感信息需要加密或让用户选择是否存储

---

## 注意事项

1. **渐进式优先**: 宁可先给低质量个性化,也不要阻断流程
2. **场景驱动**: 根据即将使用的技能决定采集什么
3. **用户控制**: 用户可以随时查看、编辑、删除自己的画像
4. **隐私透明**: 清楚告知信息将如何使用
5. **自动化与确认结合**: 自动提取新信息,但重要更新需要用户确认

---

## 元数据
- **版本**: v1.0
- **作者**: [您的名字]
- **创建时间**: 2026-06-03
- **适用模型**: TRAE SOLO
- **关键词**: 上下文管理, 用户画像, 冷启动, 渐进式采集, 个性化基础
- **依赖技能**: 被所有个性化技能依赖
- **关联技能**: human3-assessment(深度采集), book-mirror, ai-body-mind-spirit

---

**核心承诺**: 让个性化技能从第一天就能用,并随着使用越来越了解你。


[DuMate AI生成]