1. Market Power : 

                  * seller가 가격을 유지하기위한 능력. 

                  * Participants 의 market power (MP)는 electric power market의 규제 완화의 주요한 개념중에 하나

                  * market design의 타고난 특성 혹은 operational parameter들을 통해서 명시되는 요소들에서 도출해 낸다.

                  * Design parameter들은 market rules (capacity, price caps, ..), pricing and settlement mechanism( type of auctions ,... ) and demand side bidding 등이 있다.

                  * Operational parameter들은이용가능한 generation technologies의 size와 type들을 의미하며 핵, 석탄,가스 하이드로 등이 존재 한다.

2. Daily operation of a day-ahead (DA) electricity market with competing market participants and random demand realizations 는 nonzero-sum stochastic games로 연구되어진다.

3. nonzero-sum stochastic game들은 competitive Markov Decision Procesess (CMDPs)로 모델링 

4. 이 논문에서는 CMDP model을 DA energy market에 적용하여 prices 와 quantity 가 multi-unit auction에 따라서 결정되는 시장에 반영 하였다.

5. CMDPs 해결을 위한 정확한 통계학적 솔루션을 얻는 방법이 없음으로 reinforcement-learning 기반접근으로 computation 측면에서 실현 가능한 정답에 근사한 답을 제시하는 방법을 사용한다.

6. Stochastic game에서 가장 중요한 기준은 "Reward Mechanism"이다. 

       *  Discounted Reward
       *  Average Reward
       *  Total Reward 

7. DA market에서는 bid를 통한 reward가 day안에 결정이 나므로 "average reward"가 적절한 기준이 된다.

8. reward의 기준은 "Stochastic game의 Nash equilibrium에 중요한 영향을 미친다"

9. Average reward criterion을 사용할 때는 nonzero-sum game에서 언제나 equilibrium이 존재한다. 그러나 이것은 "irreducible game"과 같은 특정 상황에 한정된다.

10. DA energy market에서의 Markov chain은 irreducible하다. bidding 전략의 어떤 조합에 대해서도 DA market의 모든 state들은 ergodic class를 형성한다.

11. 


