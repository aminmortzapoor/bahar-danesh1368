
import 'package:flutter/material.dart';

void main() {
  runApp(const BaharDanesh());
}

const navy = Color(0xFF172B4D);
const gold = Color(0xFFC49A45);
const cream = Color(0xFFFAF6ED);

class BaharDanesh extends StatelessWidget {
  const BaharDanesh({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'بهار دانش',
      theme: ThemeData(
        scaffoldBackgroundColor: cream,
        colorScheme: ColorScheme.fromSeed(seedColor: navy),
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int grade = 1;

  final List<String> books = [
    'فارسی',
    'نگارش فارسی',
    'ریاضی',
    'علوم تجربی',
    'مطالعات اجتماعی',
    'قرآن',
    'هدیه‌های آسمان',
    'هنر',
  ];

  final List<IconData> icons = [
    Icons.menu_book,
    Icons.edit_note,
    Icons.calculate,
    Icons.science,
    Icons.public,
    Icons.auto_stories,
    Icons.light_mode,
    Icons.palette,
  ];

  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.rtl,
      child: Scaffold(
        appBar: AppBar(
          backgroundColor: navy,
          foregroundColor: Colors.white,
          title: const Text(
            'بهار دانش',
            style: TextStyle(
              fontSize: 24,
              fontWeight: FontWeight.bold,
            ),
          ),
          centerTitle: true,
        ),
        body: ListView(
          padding: const EdgeInsets.all(18),
          children: [
            Container(
              padding: const EdgeInsets.all(20),
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [navy, Color(0xFF345477)],
                ),
                borderRadius: BorderRadius.circular(25),
              ),
              child: Column(
                children: [
                  const CircleAvatar(
                    radius: 48,
                    backgroundColor: gold,
                    child: Icon(
                      Icons.person,
                      size: 60,
                      color: Colors.white,
                    ),
                  ),
                  const SizedBox(height: 15),
                  const Text(
                    'به دنیای دانایی خوش آمدید',
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 20,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  const SizedBox(height: 12),
                  const Text(
                    'اپلیکیشن آموزشی دانش‌آموزان ابتدایی',
                    style: TextStyle(color: Colors.white70),
                  ),
                  const SizedBox(height: 15),
                  const Text(
                    'طراح: امین مرتضی پور',
                    style: TextStyle(
                      color: Color(0xFFFFD98A),
                      fontSize: 16,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ],
              ),
            ),

            const SizedBox(height: 25),

            const Text(
              'پایه تحصیلی خود را انتخاب کنید',
              style: TextStyle(
                color: navy,
                fontSize: 19,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 12),

            Wrap(
              spacing: 8,
              runSpacing: 8,
              children: List.generate(6, (i) {
                return ChoiceChip(
                  label: Text('پایه ${i + 1}'),
                  selected: grade == i + 1,
                  selectedColor: gold,
                  onSelected: (_) {
                    setState(() {
                      grade = i + 1;
                    });
                  },
                );
              }),
            ),

            const SizedBox(height: 25),

            Text(
              'کتاب‌های پایه $grade',
              style: const TextStyle(
                color: navy,
                fontSize: 21,
                fontWeight: FontWeight.bold,
              ),
            ),

            const SizedBox(height: 15),

            GridView.builder(
              shrinkWrap: true,
              physics: const NeverScrollableScrollPhysics(),
              itemCount: books.length,
              gridDelegate:
                  const SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 2,
                crossAxisSpacing: 12,
                mainAxisSpacing: 12,
                childAspectRatio: 0.9,
              ),
              itemBuilder: (context, index) {
                return InkWell(
                  borderRadius: BorderRadius.circular(20),
                  onTap: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (_) => BookPage(
                          title: books[index],
                          grade: grade,
                          icon: icons[index],
                        ),
                      ),
                    );
                  },
                  child: Container(
                    decoration: BoxDecoration(
                      color: Colors.white,
                      borderRadius: BorderRadius.circular(20),
                      border: Border.all(
                        color: gold.withOpacity(0.5),
                      ),
                    ),
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Icon(
                          icons[index],
                          size: 55,
                          color: navy,
                        ),
                        const SizedBox(height: 15),
                        Text(
                          books[index],
                          textAlign: TextAlign.center,
                          style: const TextStyle(
                            fontSize: 17,
                            fontWeight: FontWeight.bold,
                            color: navy,
                          ),
                        ),
                        const SizedBox(height: 8),
                        Text(
                          'پایه $grade',
                          style: const TextStyle(color: gold),
                        ),
                      ],
                    ),
                  ),
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}

class BookPage extends StatelessWidget {
  final String title;
  final int grade;
  final IconData icon;

  const BookPage({
    super.key,
    required this.title,
    required this.grade,
    required this.icon,
  });

  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.rtl,
      child: Scaffold(
        appBar: AppBar(
          title: Text(title),
          backgroundColor: navy,
          foregroundColor: Colors.white,
        ),
        body: Padding(
          padding: const EdgeInsets.all(20),
          child: Column(
            children: [
              Icon(icon, size: 90, color: gold),
              const SizedBox(height: 20),
              Text(
                title,
                style: const TextStyle(
                  fontSize: 25,
                  color: navy,
                  fontWeight: FontWeight.bold,
                ),
              ),
              Text('پایه تحصیلی $grade'),
              const Divider(height: 40),
              const Text(
                'به بخش آموزش خوش آمدید.',
                style: TextStyle(fontSize: 20),
              ),
              const SizedBox(height: 15),
              const Text(
                'درس‌ها و مطالب آموزشی این کتاب در این قسمت قرار می‌گیرند.',
                textAlign: TextAlign.center,
                style: TextStyle(fontSize: 16, height: 2),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
