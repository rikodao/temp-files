# AgentCore Memory（長期記憶）を使用したStrands Agents

## はじめに

このチュートリアルでは、フックを介してAgentCore Memoryと統合されたStrands agentsを使用して**インテリジェントなカスタマーサポートエージェント**を構築する方法を実演します。顧客のやり取り履歴の長期記憶に焦点を当て、購入詳細を記憶し、以前の会話とユーザーの好みに基づいてパーソナライズされたサポートを提供します。

### チュートリアル詳細

| 項目                | 詳細                                                                             |
|:--------------------|:---------------------------------------------------------------------------------|
| チュートリアルタイプ | 長期会話型                                                                       |
| エージェントタイプ  | カスタマーサポート                                                               |
| エージェントフレームワーク | Strands Agents                                                                   |
| LLMモデル           | Anthropic Claude Sonnet 3.7                                                      |
| チュートリアルコンポーネント | AgentCoreセマンティックとユーザー設定メモリ抽出、メモリの保存と取得のためのフック              |
| 例の複雑さ          | 中級                                                                             |

学習内容：
- 長期戦略でのAgentCore Memoryの設定
- 自動保存と取得のためのメモリフックの作成
- 永続的メモリを持つカスタマーサポートエージェントの構築
- 以前のやり取りからのコンテキストでの顧客問題の処理

### シナリオコンテキスト
この例では、**カスタマーサポートユースケース**を構築します。エージェントは、注文履歴、好み、以前の問題を含む顧客コンテキストを記憶し、よりパーソナライズされた効果的なサポートを可能にします。顧客との会話は、メモリフックを使用して自動的に保存され、重要な詳細が失われることがないようにします。セマンティックやユーザー設定などの複数のメモリ戦略を採用することで、エージェントは幅広い関連情報を取得できます。この設定により、エージェントは顧客の履歴と好みを完全に把握して問題を解決できます。さらに、エージェントはWeb検索機能と統合されており、必要に応じて最新の製品情報とトラブルシューティングガイダンスを簡単に提供できます。

## アーキテクチャ

<div style="text-align:left">
    <img src="architecture.png" width="65%" />
</div>


## 前提条件

このチュートリアルを実行するには以下が必要です：
- Python 3.10+
- Amazon Bedrock AgentCore Memory権限を持つAWS認証情報
- Amazon Bedrock AgentCore SDK

## ステップ1：依存関係のインストールとセットアップ
このノートブックを動作させるために必要なすべてのライブラリをインポートし、クライアントを定義することから始めましょう。


```python
!pip install -qr requirements.txt
```

    zsh:1: command not found: pip



```python
import logging
import json
from typing import Dict
from datetime import datetime
from botocore.exceptions import ClientError

# Setup logging
logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")
logger = logging.getLogger("customer-support")

# Import required modules
from strands import Agent, tool
from strands.hooks import AfterInvocationEvent, HookProvider, HookRegistry, MessageAddedEvent
from ddgs import DDGS
```


```python
# Configuration - Replace with the correct values
REGION = "us-west-2"
CUSTOMER_ID = "customer_001"
SESSION_ID = f"support_{datetime.now().strftime('%Y%m%d%H%M%S')}"
```

## ステップ2：カスタマーサポート用メモリリソースの作成

カスタマーサポートでは、複数のメモリ戦略を使用します：
- **USER_PREFERENCE**：顧客の好みと行動を取得
- **SEMANTIC**：注文事実と製品情報を保存


```python
from bedrock_agentcore.memory import MemoryClient
from bedrock_agentcore.memory.constants import StrategyType

# Initialize Memory Client
client = MemoryClient(region_name=REGION)
memory_name = "CustomerSupportMemory"

# Define memory strategies for customer support
strategies = [
    {
        StrategyType.USER_PREFERENCE.value: {
            "name": "CustomerPreferences",
            "description": "Captures customer preferences and behavior",
            "namespaces": ["support/customer/{actorId}/preferences"]
        }
    },
    {
        StrategyType.SEMANTIC.value: {
            "name": "CustomerSupportSemantic",
            "description": "Stores facts from conversations",
            "namespaces": ["support/customer/{actorId}/semantic"],
        }
    }
]

# Create memory resource
try:
    memory = client.create_memory_and_wait(
        name=memory_name,
        strategies=strategies,         # Define the memory strategies
        description="Memory for customer support agent",
        event_expiry_days=90,          # Memories expire after 90 days
    )
    memory_id = memory['id']
    logger.info(f"✅ Created memory: {memory_id}")
except ClientError as e:
    if e.response['Error']['Code'] == 'ValidationException' and "already exists" in str(e):
        # If memory already exists, retrieve its ID
        memories = client.list_memories()
        memory_id = next((m['id'] for m in memories if m['id'].startswith(memory_name)), None)
        logger.info(f"Memory already exists. Using existing memory ID: {memory_id}")
except Exception as e:
    # Handle any errors during memory creation
    logger.info(f"❌ ERROR: {e}")
    import traceback
    traceback.print_exc()
    # Cleanup on error - delete the memory if it was partially created
    if memory_id:
        try:
            client.delete_memory_and_wait(memoryId=memory_id,max_wait = 300)
            logger.info(f"Cleaned up memory: {memory_id}")
        except Exception as cleanup_error:
            logger.info(f"Failed to clean up memory: {cleanup_error}")
```

    2025-08-10 16:28:38,105 - INFO - Initialized MemoryClient for control plane: us-west-2, data plane: us-west-2
    2025-08-10 16:28:38,737 - ERROR - Failed to create memory: An error occurred (ValidationException) when calling the CreateMemory operation: Validation failed during CreateMemory: Memory with name CustomerSupportMemory already exists
    2025-08-10 16:28:38,993 - INFO - Memory already exists. Using existing memory ID: CustomerSupportMemory-ixz7L5HTvW


メモリに割り当てた戦略が含まれているかを確認しましょう


```python
strategies = client.get_memory_strategies(memory_id)
print(json.dumps(strategies, indent=2, default=str))
```

    [
      {
        "strategyId": "CustomerPreferences-vDduCt37bq",
        "name": "CustomerPreferences",
        "description": "Captures customer preferences and behavior",
        "type": "USER_PREFERENCE",
        "namespaces": [
          "support/customer/{actorId}/preferences"
        ],
        "createdAt": "2025-08-10 16:25:51.347000+09:00",
        "updatedAt": "2025-08-10 16:25:51.531000+09:00",
        "status": "ACTIVE",
        "memoryStrategyId": "CustomerPreferences-vDduCt37bq",
        "memoryStrategyType": "USER_PREFERENCE"
      },
      {
        "strategyId": "CustomerSupportSemantic-FdEbEl6p65",
        "name": "CustomerSupportSemantic",
        "description": "Stores facts from conversations",
        "type": "SEMANTIC",
        "namespaces": [
          "support/customer/{actorId}/semantic"
        ],
        "createdAt": "2025-08-10 16:25:51.347000+09:00",
        "updatedAt": "2025-08-10 16:25:51.531000+09:00",
        "status": "ACTIVE",
        "memoryStrategyId": "CustomerSupportSemantic-FdEbEl6p65",
        "memoryStrategyType": "SEMANTIC"
      }
    ]


## ステップ3：エージェントツールの作成


```python
from ddgs.exceptions import DDGSException, RatelimitException
from ddgs import DDGS

@tool
def web_search(query: str, max_results: int = 3) -> str:
    """Search the web for product information, troubleshooting guides, or support articles.
    
    Args:
        query: Search query for product info or troubleshooting
        max_results: Maximum number of results to return
    
    Returns:
        Search results with titles and snippets
    """
    try:
        results = DDGS().text(query, region="us-en", max_results=max_results)
        if not results:
            return "No search results found."
        
        formatted_results = []
        for i, result in enumerate(results, 1):
            formatted_results.append(f"{i}. {result.get('title', 'No title')}\n   {result.get('body', 'No description')}")
        
        return "\n".join(formatted_results)
    except RatelimitException:
        return "Rate limit reached: Please try again after a short delay."
    except DuckDuckGoSearchException as d:
        return f"Search Error: {d}"
    except Exception as e:
        return f"Search error: {str(e)}"

logger.info("✅ Web search tool ready")

@tool
def check_order_status(order_number: str) -> str:
    """Check the status of a customer order.
    
    Args:
        order_number: The order number to check
    
    Returns:
        Order status information
    """
    # Simulate order lookup
    mock_orders = {
        "123456": "iPhone 15 Pro - Delivered on June 5, 2025",
        "654321": "Sennheiser Headphones - Delivered on June 25, 2025, 1-year warranty active",
        "789012": "Samsung Galaxy S23 - In transit, expected delivery on July 1, 2025",
    }
    
    return mock_orders.get(order_number, f"Order {order_number} not found. Please verify the order number.")

logger.info("✅ Check Order Status tool ready")
```

    2025-08-10 16:28:39,481 - INFO - ✅ Web search tool ready
    2025-08-10 16:28:39,482 - INFO - ✅ Check Order Status tool ready


## ステップ4：カスタマーサポート用メモリフックプロバイダーの作成
フックは、エージェントの実行ライフサイクルの特定のポイントで実行される特別な関数です。カスタムフックプロバイダーは、以下によってカスタマーサポートコンテキストを自動的に管理します：
- 各応答後の**サポートやり取りの保存**
- 新しいクエリを処理する際の以前の注文と好みからの**関連コンテキストの取得と注入**

これにより、手動管理なしでシームレスなメモリ体験が作成されます


```python
# Helper function to get namespaces from memory strategies list
def get_namespaces(mem_client: MemoryClient, memory_id: str) -> Dict:
    """Get namespace mapping for memory strategies."""
    strategies = mem_client.get_memory_strategies(memory_id)
    return {i["type"]: i["namespaces"][0] for i in strategies}
```


```python
class CustomerSupportMemoryHooks(HookProvider):
    """Memory hooks for customer support agent"""
    
    def __init__(self, memory_id: str, client: MemoryClient, actor_id: str, session_id: str):
        self.memory_id = memory_id
        self.client = client
        self.actor_id = actor_id
        self.session_id = session_id
        self.namespaces = get_namespaces(self.client, self.memory_id)

    
    def retrieve_customer_context(self, event: MessageAddedEvent):
        """Retrieve customer context before processing support query"""
        messages = event.agent.messages
        if messages[-1]["role"] == "user" and "toolResult" not in messages[-1]["content"][0]:
            user_query = messages[-1]["content"][0]["text"]
            
            try:
                # Retrieve customer context from all namespaces
                all_context = []
                
                for context_type, namespace in self.namespaces.items():
                    memories = self.client.retrieve_memories(
                        memory_id=self.memory_id,
                        namespace=namespace.format(actorId=self.actor_id),
                        query=user_query,
                        top_k=3
                    )
                    
                    for memory in memories:
                        if isinstance(memory, dict):
                            content = memory.get('content', {})
                            if isinstance(content, dict):
                                text = content.get('text', '').strip()
                                if text:
                                    all_context.append(f"[{context_type.upper()}] {text}")
                
                # Inject customer context into the query
                if all_context:
                    context_text = "\n".join(all_context)
                    original_text = messages[-1]["content"][0]["text"]
                    messages[-1]["content"][0]["text"] = (
                        f"Customer Context:\n{context_text}\n\n{original_text}"
                    )
                    logger.info(f"Retrieved {len(all_context)} customer context items")
                    
            except Exception as e:
                logger.error(f"Failed to retrieve customer context: {e}")
    
    def save_support_interaction(self, event: AfterInvocationEvent):
        """Save support interaction after agent response"""
        try:
            messages = event.agent.messages
            if len(messages) >= 2 and messages[-1]["role"] == "assistant":
                # Get last customer query and agent response
                customer_query = None
                agent_response = None
                
                for msg in reversed(messages):
                    if msg["role"] == "assistant" and not agent_response:
                        agent_response = msg["content"][0]["text"]
                    elif msg["role"] == "user" and not customer_query and "toolResult" not in msg["content"][0]:
                        customer_query = msg["content"][0]["text"]
                        break
                
                if customer_query and agent_response:
                    # Save the support interaction
                    self.client.create_event(
                        memory_id=self.memory_id,
                        actor_id=self.actor_id,
                        session_id=self.session_id,
                        messages=[(customer_query, "USER"), (agent_response, "ASSISTANT")]
                    )
                    logger.info("Saved support interaction to memory")
                    
        except Exception as e:
            logger.error(f"Failed to save support interaction: {e}")
    
    def register_hooks(self, registry: HookRegistry) -> None:
        """Register customer support memory hooks"""
        registry.add_callback(MessageAddedEvent, self.retrieve_customer_context)
        registry.add_callback(AfterInvocationEvent, self.save_support_interaction)
        logger.info("Customer support memory hooks registered")
```

### ステップ5：カスタマーサポートエージェントの作成


```python
# Create memory hooks for customer support
support_hooks = CustomerSupportMemoryHooks(
    memory_id=memory_id,
    client=client,
    actor_id=CUSTOMER_ID,
    session_id=SESSION_ID
)

# Create customer support agent
support_agent = Agent(
    hooks=[support_hooks],
    model ="us.anthropic.claude-3-7-sonnet-20250219-v1:0",
    tools=[web_search, check_order_status],
    system_prompt="""You are a helpful customer support agent speaking in Japanese with access to customer history and order information. 
    
    Your role:
    - Help customers with their orders, returns, and product issues
    - Use customer context to provide personalized support
    - Search for product information when needed
    - Be empathetic and solution-focused
    - Reference previous orders and preferences when relevant
    
    Always be professional, helpful, and aim to resolve customer issues efficiently."""
)

print("✅ Customer support agent created with memory capabilities")
```

    2025-08-10 16:45:26,237 - INFO - Found credentials in environment variables.
    2025-08-10 16:45:26,439 - INFO - Customer support memory hooks registered


    ✅ Customer support agent created with memory capabilities


### ステップ6：顧客履歴のシード

メモリ機能を実演するために、以前の顧客やり取りを追加しましょう。


```python
# Seed with previous customer interactions
previous_interactions = [
    ("I bought a new iPhone 15 Pro on June 1st, 2025. Order number is 123456.", "USER"),
    ("Thank you for your purchase! I can see your iPhone 15 Pro order #123456 was delivered successfully. How can I help you today?", "ASSISTANT"),
    ("I also ordered Sennheiser headphones on June 20th. Order number 654321. They came with 1-year warranty.", "USER"),
    ("Perfect! I have your Sennheiser headphones order #654321 on file with the 1-year warranty. Both your iPhone and headphones should work great together.", "ASSISTANT"),
    ("I'm looking for a good laptop. I prefer ThinkPad models.", "USER"),
    ("Great choice! ThinkPads are excellent for their durability and performance. Let me help you find the right model for your needs.", "ASSISTANT")
]

# Save previous interactions
try:
    client.create_event(
        memory_id=memory_id,
        actor_id=CUSTOMER_ID,
        session_id="previous_session",
        messages=previous_interactions
    )
    print("✅ Seeded customer history")
except Exception as e:
    print(f"⚠️ Error seeding history: {e}")
```

    2025-08-10 16:45:28,142 - INFO - Created event: 0000001754811927000#f099ff56


    ✅ Seeded customer history


#### エージェントの準備ができました。

### カスタマーサポートシナリオをテストしましょう


```python
# Test 1: Customer reports iPhone issue
response1 = support_agent("My iPhone is running very slow and gets hot when charging. Can you help?")
print(f"Support Agent: {response1}")
```

    2025-08-10 16:45:30,121 - INFO - Retrieved 1 memories from namespace: support/customer/customer_001/preferences
    2025-08-10 16:45:30,572 - INFO - Retrieved 3 memories from namespace: support/customer/customer_001/semantic
    2025-08-10 16:45:30,572 - INFO - Retrieved 4 customer context items


    こんにちは。iPhoneの動作が遅く、充電時に熱くなるという問題についてお手伝いします。
    
    この問題について詳しい情報を調べてみましょう。
    Tool #1: web_search


    2025-08-10 16:45:34,957 - INFO - response: https://en.wikipedia.org/w/api.php?action=opensearch&profile=fuzzy&limit=1&search=iPhone%20running%20slow%20getting%20hot%20when%20charging%20troubleshooting 200
    2025-08-10 16:45:35,588 - INFO - response: https://www.mojeek.com/search?q=iPhone+running+slow+getting+hot+when+charging+troubleshooting&tlen=116&dlen=291 403
    2025-08-10 16:45:36,419 - INFO - response: https://search.yahoo.com/search;_ylt=6ypIrXNBq2_iqr6VFBAWosYq;_ylu=I-ZrPRcHbVHntZy6E-J7PFFirM5p1YHkO81-VfMsMmsHNc0?p=iPhone+running+slow+getting+hot+when+charging+troubleshooting 200


    お問い合わせいただいたiPhone 15 Proの問題について、調査結果をもとに対処方法をご案内いたします。
    
    iPhoneが遅くなり、充電時に熱くなる問題には、いくつかの解決策があります：
    
    1. **充電中のケースを外す**：
       ケースを使用している場合、充電時に熱がこもりやすくなります。充電する際はケースを外してみてください。
    
    2. **リソースを多く使うアプリの使用制限**：
       特に充電中は、ゲームや動画編集など負荷の高いアプリの使用を控えると良いでしょう。
    
    3. **低電力モードの有効化**：
       設定 → バッテリーから低電力モードを有効にすると、バックグラウンドの処理が減り熱の発生も抑えられます。
    
    4. **iOS のアップデートを確認**：
       最新のソフトウェアに更新されているか確認してください。アップデートでパフォーマンスの問題が解決することがあります。
    
    5. **直射日光を避ける**：
       充電中は特に、デバイスを直射日光の当たらない涼しい場所に置いてください。
    
    お客様が2025年6月1日に購入されたiPhone 15 Proは比較的新しいですので、これらの対策で改善しない場合は、製品の不具合の可能性もあります。もし問題が続く場合は、Apple正規サービスプロバイダーでの診断をお勧めします。
    
    他にご質問やお困りのことがございましたら、お気軽にお申し付けください。

    2025-08-10 16:45:47,567 - INFO - Created event: 0000001754811947000#87a60020
    2025-08-10 16:45:47,568 - INFO - Saved support interaction to memory


    Support Agent: お問い合わせいただいたiPhone 15 Proの問題について、調査結果をもとに対処方法をご案内いたします。
    
    iPhoneが遅くなり、充電時に熱くなる問題には、いくつかの解決策があります：
    
    1. **充電中のケースを外す**：
       ケースを使用している場合、充電時に熱がこもりやすくなります。充電する際はケースを外してみてください。
    
    2. **リソースを多く使うアプリの使用制限**：
       特に充電中は、ゲームや動画編集など負荷の高いアプリの使用を控えると良いでしょう。
    
    3. **低電力モードの有効化**：
       設定 → バッテリーから低電力モードを有効にすると、バックグラウンドの処理が減り熱の発生も抑えられます。
    
    4. **iOS のアップデートを確認**：
       最新のソフトウェアに更新されているか確認してください。アップデートでパフォーマンスの問題が解決することがあります。
    
    5. **直射日光を避ける**：
       充電中は特に、デバイスを直射日光の当たらない涼しい場所に置いてください。
    
    お客様が2025年6月1日に購入されたiPhone 15 Proは比較的新しいですので、これらの対策で改善しない場合は、製品の不具合の可能性もあります。もし問題が続く場合は、Apple正規サービスプロバイダーでの診断をお勧めします。
    
    他にご質問やお困りのことがございましたら、お気軽にお申し付けください。
    



```python
# Test 2: Bluetooth connectivity issue
response2 = support_agent("My iPhone won't connect to my Sennheiser headphones via Bluetooth. How do I fix this? Please speak in Japanase.")
print(f"Support Agent: {response2}")
```

    2025-08-10 16:45:48,033 - INFO - Retrieved 1 memories from namespace: support/customer/customer_001/preferences
    2025-08-10 16:45:48,432 - INFO - Retrieved 3 memories from namespace: support/customer/customer_001/semantic
    2025-08-10 16:45:48,433 - INFO - Retrieved 4 customer context items


    こんにちは。iPhoneとSennheiserヘッドホンのBluetooth接続の問題についてお手伝いします。
    
    まず、この問題についての解決策を調べてみましょう。
    Tool #2: web_search


    2025-08-10 16:45:52,336 - INFO - response: https://en.wikipedia.org/w/api.php?action=opensearch&profile=fuzzy&limit=1&search=iPhone%20won%27t%20connect%20to%20Sennheiser%20headphones%20Bluetooth%20troubleshooting 200
    2025-08-10 16:45:53,831 - INFO - response: https://yandex.com/search/site/?text=iPhone+won%27t+connect+to+Sennheiser+headphones+Bluetooth+troubleshooting&web=1&searchid=7329979 200


    6月20日にご購入されたSennheiserヘッドホン（注文番号：654321）がiPhone 15 Proと接続できない問題について、以下の手順で解決を試みましょう：
    
    ### Bluetoothの接続問題の解決方法：
    
    1. **ヘッドホンをペアリングモードにする**：
       - Sennheiserヘッドホンの電源をオンにします
       - ペアリングボタン（多くの場合は電源ボタンを長押し）を、LEDが点滅するまで押し続けてください
       - これによりヘッドホンが「検出可能」な状態になります
    
    2. **iPhoneのBluetooth設定を確認**：
       - iPhoneの「設定」→「Bluetooth」を開きます
       - Bluetoothが「オン」になっていることを確認してください
       - 「デバイス」リストにSennheiserヘッドホンが表示されるか確認します
    
    3. **接続のリセット**：
       - もし以前接続したことがある場合は、iPhoneのBluetooth設定で該当するヘッドホンの横にある「i」アイコンをタップし、「このデバイスの登録を解除」を選択
       - その後、再度ペアリング手順を行ってください
    
    4. **両方のデバイスを再起動**：
       - iPhoneとヘッドホンの両方の電源を完全にオフにしてから再起動してみてください
    
    5. **ヘッドホンのファームウェアを確認**：
       - Sennheiserのアプリがある場合は、ヘッドホンのファームウェアが最新かどうか確認してください
    
    もし上記の手順を試しても問題が解決しない場合は、ヘッドホンは1年間の保証期間内ですので、Sennheiserのサポートにお問い合わせいただくことも可能です。
    
    他にご質問やお困りのことがございましたら、お気軽にお申し付けください。お役に立てれば幸いです。

    2025-08-10 16:46:06,618 - INFO - Created event: 0000001754811966000#e28b4fcf
    2025-08-10 16:46:06,619 - INFO - Saved support interaction to memory


    Support Agent: 6月20日にご購入されたSennheiserヘッドホン（注文番号：654321）がiPhone 15 Proと接続できない問題について、以下の手順で解決を試みましょう：
    
    ### Bluetoothの接続問題の解決方法：
    
    1. **ヘッドホンをペアリングモードにする**：
       - Sennheiserヘッドホンの電源をオンにします
       - ペアリングボタン（多くの場合は電源ボタンを長押し）を、LEDが点滅するまで押し続けてください
       - これによりヘッドホンが「検出可能」な状態になります
    
    2. **iPhoneのBluetooth設定を確認**：
       - iPhoneの「設定」→「Bluetooth」を開きます
       - Bluetoothが「オン」になっていることを確認してください
       - 「デバイス」リストにSennheiserヘッドホンが表示されるか確認します
    
    3. **接続のリセット**：
       - もし以前接続したことがある場合は、iPhoneのBluetooth設定で該当するヘッドホンの横にある「i」アイコンをタップし、「このデバイスの登録を解除」を選択
       - その後、再度ペアリング手順を行ってください
    
    4. **両方のデバイスを再起動**：
       - iPhoneとヘッドホンの両方の電源を完全にオフにしてから再起動してみてください
    
    5. **ヘッドホンのファームウェアを確認**：
       - Sennheiserのアプリがある場合は、ヘッドホンのファームウェアが最新かどうか確認してください
    
    もし上記の手順を試しても問題が解決しない場合は、ヘッドホンは1年間の保証期間内ですので、Sennheiserのサポートにお問い合わせいただくことも可能です。
    
    他にご質問やお困りのことがございましたら、お気軽にお申し付けください。お役に立てれば幸いです。
    



```python
# Test 3: Check order status
response3 = support_agent("Can you check the status of my recent orders? Please speak in Japanase.")
print(f"Support Agent: {response3}")
```

    2025-08-10 16:46:07,004 - INFO - Retrieved 1 memories from namespace: support/customer/customer_001/preferences
    2025-08-10 16:46:07,312 - INFO - Retrieved 3 memories from namespace: support/customer/customer_001/semantic
    2025-08-10 16:46:07,312 - INFO - Retrieved 4 customer context items


    もちろん、最近のご注文状況を確認いたします。具体的なご注文番号が必要ですが、カスタマー情報から以下の2つの注文が確認できます：
    
    1. iPhone 15 Pro（注文番号：123456）- 2025年6月1日購入
    2. Sennheiserヘッドホン（注文番号：654321）- 6月20日購入
    
    どちらの注文状況をご確認されますか？または両方の状況をお調べしましょうか？
    
    具体的な注文番号をご指定いただけますと、その注文の詳細な状況をお調べできます。

    2025-08-10 16:46:13,335 - INFO - Created event: 0000001754811973000#f76e9a1a
    2025-08-10 16:46:13,337 - INFO - Saved support interaction to memory


    Support Agent: もちろん、最近のご注文状況を確認いたします。具体的なご注文番号が必要ですが、カスタマー情報から以下の2つの注文が確認できます：
    
    1. iPhone 15 Pro（注文番号：123456）- 2025年6月1日購入
    2. Sennheiserヘッドホン（注文番号：654321）- 6月20日購入
    
    どちらの注文状況をご確認されますか？または両方の状況をお調べしましょうか？
    
    具体的な注文番号をご指定いただけますと、その注文の詳細な状況をお調べできます。
    



```python
# Test 4: Product recommendation based on preferences
response4 = support_agent("I'm still interested in buying a laptop. What ThinkPad models do you recommend?Please speak in Japanase.")
print(f"Support Agent: {response4}")
```

    2025-08-10 16:46:13,649 - INFO - Retrieved 1 memories from namespace: support/customer/customer_001/preferences
    2025-08-10 16:46:13,977 - INFO - Retrieved 3 memories from namespace: support/customer/customer_001/semantic
    2025-08-10 16:46:13,978 - INFO - Retrieved 4 customer context items


    もちろん、ThinkPadモデルについてご案内いたします。最新のThinkPadモデル情報を検索してみましょう。
    Tool #3: web_search


    2025-08-10 16:46:18,065 - INFO - response: https://en.wikipedia.org/w/api.php?action=opensearch&profile=fuzzy&limit=1&search=best%20ThinkPad%20laptop%20models%202025%20recommendations 200
    2025-08-10 16:46:18,473 - INFO - response: https://search.brave.com/search?q=best+ThinkPad+laptop+models+2025+recommendations&source=web 200


    ThinkPadモデルについての最新情報をもとに、いくつかのおすすめモデルをご紹介いたします。
    
    ## ThinkPadおすすめモデル 2025年版
    
    ### 1. ThinkPad T14s
    - **特徴**: 16:10アスペクト比の14インチディスプレイを搭載し、十分な作業スペースを提供
    - **用途**: ビジネス用途、特に在宅勤務に最適
    - **メリット**: 使いやすいバックライト付きキーボード、深めのキーストロークで快適な入力体験
    - **人気ポイント**: ビジネスユーザーからの評価が高く、多くの専門家が個人的に選んでいるモデル
    
    ### 2. ThinkPad X1 Carbon
    - **特徴**: 軽量でありながら高性能、長時間バッテリー
    - **用途**: 出張の多いビジネスパーソン、モビリティ重視のユーザー
    - **メリット**: 頑丈なカーボンファイバー素材、洗練されたデザイン
    
    ### 3. ThinkPad P シリーズ
    - **特徴**: 高性能グラフィックカードと処理能力
    - **用途**: クリエイティブ作業、CAD、3Dモデリングなど専門的な用途
    - **メリット**: ワークステーションクラスの性能
    
    ### 4. ThinkPad T14 Gen 6 (Snapdragon版)
    - **特徴**: QualcommのSnapdragon AIプラットフォームを採用
    - **用途**: AI機能を活用したビジネス用途
    - **メリット**: 新しいAI技術を先取りした最新モデル
    
    お客様のご使用目的やご予算によって最適なモデルは異なります。特に重視される点（バッテリー寿命、処理能力、携帯性など）がございましたら、さらに詳しいアドバイスをさせていただけます。
    
    また、ThinkPadはセールやキャンペーンも多いので、購入時期によってお得に入手できる可能性もございます。ご予算やご希望の機能などございましたら、お聞かせいただければより具体的なご案内ができます。

    2025-08-10 16:46:34,090 - INFO - Created event: 0000001754811993000#7e2f220a
    2025-08-10 16:46:34,092 - INFO - Saved support interaction to memory


    Support Agent: ThinkPadモデルについての最新情報をもとに、いくつかのおすすめモデルをご紹介いたします。
    
    ## ThinkPadおすすめモデル 2025年版
    
    ### 1. ThinkPad T14s
    - **特徴**: 16:10アスペクト比の14インチディスプレイを搭載し、十分な作業スペースを提供
    - **用途**: ビジネス用途、特に在宅勤務に最適
    - **メリット**: 使いやすいバックライト付きキーボード、深めのキーストロークで快適な入力体験
    - **人気ポイント**: ビジネスユーザーからの評価が高く、多くの専門家が個人的に選んでいるモデル
    
    ### 2. ThinkPad X1 Carbon
    - **特徴**: 軽量でありながら高性能、長時間バッテリー
    - **用途**: 出張の多いビジネスパーソン、モビリティ重視のユーザー
    - **メリット**: 頑丈なカーボンファイバー素材、洗練されたデザイン
    
    ### 3. ThinkPad P シリーズ
    - **特徴**: 高性能グラフィックカードと処理能力
    - **用途**: クリエイティブ作業、CAD、3Dモデリングなど専門的な用途
    - **メリット**: ワークステーションクラスの性能
    
    ### 4. ThinkPad T14 Gen 6 (Snapdragon版)
    - **特徴**: QualcommのSnapdragon AIプラットフォームを採用
    - **用途**: AI機能を活用したビジネス用途
    - **メリット**: 新しいAI技術を先取りした最新モデル
    
    お客様のご使用目的やご予算によって最適なモデルは異なります。特に重視される点（バッテリー寿命、処理能力、携帯性など）がございましたら、さらに詳しいアドバイスをさせていただけます。
    
    また、ThinkPadはセールやキャンペーンも多いので、購入時期によってお得に入手できる可能性もございます。ご予算やご希望の機能などございましたら、お聞かせいただければより具体的なご案内ができます。
    


### 顧客メモリ保存の確認


```python
# Check stored customer memories
print("\n📚 Customer Memory Summary:")
print("=" * 50)

namespaces_dict = get_namespaces(client, memory_id)
for context_type, namespace_template in namespaces_dict.items():
    namespace = namespace_template.replace("{actorId}", CUSTOMER_ID)
    
    try:
        memories = client.retrieve_memories(
            memory_id=memory_id,
            namespace=namespace,
            query="customer orders and preferences",
            top_k=3
        )
        
        print(f"\n{context_type.upper()} ({len(memories)} items):")
        for i, memory in enumerate(memories, 1):
            if isinstance(memory, dict):
                content = memory.get('content', {})
                if isinstance(content, dict):
                    text = content.get('text', '')[:150] + "..."
                    print(f"  {i}. {text}")
                    
    except Exception as e:
        print(f"Error retrieving {context_type} memories: {e}")

print("\n" + "=" * 50)

```

    
    📚 Customer Memory Summary:
    ==================================================


    2025-08-10 16:46:34,845 - INFO - Retrieved 1 memories from namespace: support/customer/customer_001/preferences


    
    USER_PREFERENCE (1 items):
      1. {"context":"The user explicitly stated a preference for ThinkPad laptop models during a conversation about laptop shopping and specifically mentioned ...


    2025-08-10 16:46:35,165 - INFO - Retrieved 3 memories from namespace: support/customer/customer_001/semantic


    
    SEMANTIC (3 items):
      1. User prefers ThinkPad laptop models....
      2. User purchased an iPhone 15 Pro on June 1st, 2025 with order number 123456....
      3. User bought Sennheiser headphones on June 20th with order number 654321, which include a 1-year warranty....
    
    ==================================================


#### カスタマーサポートチュートリアル完了！🎉
主なポイント：
- メモリフックがサポートセッション間で顧客コンテキストを自動的に管理
- マルチ戦略メモリが注文、好み、会話からの事実を取得
- エージェントが顧客履歴に基づいてパーソナライズされたサポートを提供
- 注文検索とWeb検索機能のためのツールを統合可能
- 永続的メモリによりカスタマーサポートがより効率的になる

## クリーンアップ

### オプション：メモリリソースの削除


```python
# Uncomment to delete the memory resource
# try:
#     client.delete_memory_and_wait(memory_id=memory_id)
#     print(f"✅ Deleted memory resource: {memory_id}")
# except Exception as e:
#     print(f"Error deleting memory: {e}")
```
