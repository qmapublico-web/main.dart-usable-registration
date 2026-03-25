import 'package:flutter/material.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: RegistrationScreen());
  }
}

class RegistrationScreen extends StatefulWidget {
  const RegistrationScreen({super.key});

  @override
  State<RegistrationScreen> createState() => _RegistrationScreenState();
}

class _RegistrationScreenState extends State<RegistrationScreen> {
  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _phoneController = TextEditingController();
  final _passwordController = TextEditingController();

  bool _loading = false;

  // Reusable InputDecoration (Requirement 4: Consistency)
  InputDecoration fieldDecoration(String label) {
    return InputDecoration(
      labelText: label, // Requirement 1: use labelText so label remains visible
      floatingLabelBehavior: FloatingLabelBehavior.auto,
      contentPadding: const EdgeInsets.symmetric(
        vertical: 16.0,
        horizontal: 12.0,
      ),
      border: OutlineInputBorder(borderRadius: BorderRadius.circular(8.0)),
    );
  }

  bool get _allFieldsFilled {
    return _nameController.text.trim().isNotEmpty &&
        _emailController.text.trim().isNotEmpty &&
        _phoneController.text.trim().isNotEmpty &&
        _passwordController.text.trim().isNotEmpty;
  }

  @override
  void initState() {
    super.initState();
    // listen to controllers to update button enabled state
    _nameController.addListener(() => setState(() {}));
    _emailController.addListener(() => setState(() {}));
    _phoneController.addListener(() => setState(() {}));
    _passwordController.addListener(() => setState(() {}));
  }

  @override
  void dispose() {
    _nameController.dispose();
    _emailController.dispose();
    _phoneController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  void _submit() async {
    if (!_allFieldsFilled || _loading) return;

    setState(() => _loading = true); // Requirement 3: show loading feedback

    await Future.delayed(const Duration(seconds: 2)); // simulate network

    setState(() => _loading = false);

    // show success SnackBar (Requirement 3)
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('Registration successful'),
          behavior: SnackBarBehavior.floating,
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    // uniform text style for consistency
    const fieldTextStyle = TextStyle(fontSize: 16.0);

    return Scaffold(
      appBar: AppBar(
        title: const Text('New User Registration'),
        centerTitle: true,
        elevation: 2,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(20.0), // Visibility: spacing and layout
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            const SizedBox(height: 8),
            const Text(
              'Create your account',
              style: TextStyle(fontSize: 20, fontWeight: FontWeight.w600),
              textAlign: TextAlign.left,
            ),
            const SizedBox(height: 18),
            // Name
            TextField(
              controller: _nameController,
              keyboardType: TextInputType.name,
              style: fieldTextStyle,
              decoration: fieldDecoration('Name'), // labelText used here
            ),
            const SizedBox(height: 12),
            // Email
            TextField(
              controller: _emailController,
              keyboardType: TextInputType.emailAddress, // Requirement 2
              style: fieldTextStyle,
              decoration: fieldDecoration('Email'),
            ),
            const SizedBox(height: 12),
            // Phone
            TextField(
              controller: _phoneController,
              keyboardType: TextInputType.phone, // Requirement 2
              style: fieldTextStyle,
              decoration: fieldDecoration('Phone Number'),
            ),
            const SizedBox(height: 12),
            // Password
            TextField(
              controller: _passwordController,
              obscureText: true,
              style: fieldTextStyle,
              decoration: fieldDecoration('Password'),
            ),
            const SizedBox(height: 20),
            // Submit button (Requirement 5: Affordance)
            SizedBox(
              height: 50,
              child: ElevatedButton(
                onPressed: _allFieldsFilled && !_loading
                    ? _submit
                    : null, // Bonus Constraint: disabled until filled
                style: ElevatedButton.styleFrom(
                  backgroundColor: Colors.blue, // distinct color
                  disabledBackgroundColor: Colors.grey.shade400,
                  padding: const EdgeInsets.symmetric(vertical: 14.0),
                  textStyle: const TextStyle(
                    fontSize: 16,
                    fontWeight: FontWeight.w600,
                  ),
                ),
                child: _loading
                    ? const SizedBox(
                        width: 20,
                        height: 20,
                        child: CircularProgressIndicator(
                          strokeWidth: 2,
                          valueColor: AlwaysStoppedAnimation(Colors.white),
                        ),
                      )
                    : const Text('Submit'),
              ),
            ),
            const SizedBox(height: 12),
            // small helper text about constraints (Visibility & Constraints)
            const Text(
              'Phone field opens numeric keyboard. Email field opens email keyboard. Submit is enabled when all fields are filled.',
              style: TextStyle(fontSize: 12, color: Colors.black54),
            ),
          ],
        ),
      ),
    );
  }
}
