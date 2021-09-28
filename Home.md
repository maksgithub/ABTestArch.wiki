## Приклад двох Split тестів
Маємо 2 спліт тести 
1. LoginFullVersion.SplitTest
2. OnboardingTrial.SplitTest

Кожен спліт тест - це по суті машина станів. 
Кожен спілт тест наслідується від класу `BaseApplicationState` 

Ось приклад переходів для спліт тесту LoginFullVersion.SplitTest. Це State Machine `LoginFullVersion.SplitTest.AppLayout.ApplicationState`
Маємо всього 2 стани LoggedOut і FullVersion (але їх можна додати 100500 без проблем). Прописано із якого стану в який ми переходимо

Зараз можемо бути FullVersion, або LoggedOut.

`{ new StateTransition<AppState, AppCommand>(AppState.LoggedOut, AppCommand.StartLogin), AppState.FullVersion },`

`{ new StateTransition<AppState, AppCommand>(AppState.FullVersion, AppCommand.ExitAccount), AppState.LoggedOut}`

В  `OnboardingTrial.SplitTest.AppLayout.ApplicationState` таких стейтів і переходів більше. При чому стейти одного спліт тесту не знають про стейти іншого (а можуть і знати за необхідності)

На кожен стан є своя ViewModel, на яку є свій DataTemplate. 

Такий підхід дає можливість реалізувати абсолютно різний flow програми для різниз тестів. Можна юзати абсолютно різний перелік станів програми для різних тестів, так як ці стани і їх State Machine інкапсульовані в окремому модулі.
На UI, ViewModel - це стан програми. Наприклад, може бути TopBar**Trial**ViewModel, TobBar**FullFersion**ViewModel, TopBar**TrialFinished**ViewModel. Тобто не TopBarViewModel знає про стан Trial, FullVersion чи TrialFinished, а State Machine знає про стан TobBar і створює відповідну ViewModel. Так ми позбудемось 100500 if-ів у ViewModel.

Ось приклад архітектури. Окремо собі живуть LoginFullVersion.SplitTest OnboardingTrial.SplitTest яких є дві State Machine для кожного тесту. Є Split.DataTemplates у яких прописаний _кістяк_ програми (тобто самі контроли, стилі лежать окремо. Тут їх немає) В Guard.Infrastructure зберігаються інтерфейси моделей, які реалізується в Guard.BL. Guard.Models.

![Arch](https://github.com/maksgithub/ABTestArch/blob/master/Architecture%20view%20for%20Guard.GUI_1.png)