## BlackJack

1.先定义静态的： class

- 1.1 Card class: 
   
  **field**: final int value 和 final enum suit;

- 1.2 Deck class: 

  **field**: List[Card] or Card[];  int dealtIndex 挡板；(记录发牌发到哪里了，此index之前不可访问，因为那些是已经发过的牌)

  **method**:  shuffle()洗牌;   Card[] dealHand(int number);发牌  

```
public void shuffle(){
  for(int i = 0; i < Cards.size(); i++){
    int j = random.nextInt(cards.size() - i) + i;
    Card card1 = Cards.get(i);
    Card card2 = Cards.get(j);
    Cards.set(i, card2);
    Cards.set(l, card1);
  }
}
```

- 1.3 Hand

  **field**: List[Card] or Card[];

  **method**: score()// BFS or DFS; addCards();

   
   
          
2. 再定义静态的模拟游戏过程： api, function, method


- 2.1 simulate the game

> game status s1 ---> rules + actions ---> s2 ---> check end ---> continue

Class play:
  **field**: Deck deck;  Hands[] hands;  HIT_UNTIL = 16;