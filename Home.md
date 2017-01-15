Welcome to the Django-python wiki!
import unittest
import sys
from models import Employee as emp
from Client import client
from .views import *
from django.contrib.auth.models import User


class Views(unittest.TestCase):
    def setUp(self):
        super(test_some_class, self).setUp()
        self.var = emp.objects.create(user='sai', access='pending')

    def test_tools_pending_success(self):
        response = self.client.get(reverse('tools', args=(self.var,)))
        self.assertRedirects(response, '/pending/', 200)

    def test_tools_exception(self):
        response = self.client.get(reverse('tools'))
        self.assertRedirects(response, '/login/', 200)

    def test_tools_render_success(self):
        url = reverse('tools')
        response = self.client.get(url)
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'tools.html')

    def test_pece_pending_success(self):
        response = self.client.get(reverse('tools', args=(self.var,)))
        self.assertRedirects(response, '/pending/', 200)

    def test_pece_exception(self):
        response = self.client.get(reverse('pece'))
        self.assertRedirects(response, '/login/', 200)

    def test_pece_check_access(self):
        tool = sys._getframe().f_code.co_name
        response = self.client.get(reverse('pece', checkAccess('Sai', tool)))
        self.assertRedirects(response, '/access/' + tool)
        
    def test_pece_render_success(self):
        url = reverse('pece')
        response = self.client.get(url)
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'pece.html')

    def test_pece_pending_success(self):
        response = self.client.get(reverse('peceqa', args=(self.var,)))
        self.assertRedirects(response, '/pending/', 200)

    def test_peceqa_check_access(self):
        tool = sys._getframe().f_code.co_name
        response = self.client.get(reverse('peceqa', checkAccess('Sai', tool)))
        self.assertRedirects(response, '/access/' + tool)

    def test_peceqa_exception:
        response = self.client.get(reverse('peceqa'))
        self.assertRedirects(response, '/login/', 200)

    def test_tiermanagement_pending_success(self):
        response = self.client.get(reverse('tiermanagement', args=(self.var,)))
        self.assertRedirects(response, '/pending/', 200)

    def test_tiermanagement_check_access(self
        tool = sys._getframe().f_code.co_name
        response = self.client.get(reverse('tiermanagement', checkAccess('Sai', tool)))
        self.assertRedirects(response, '/access/' + tool)

    def test_tiermanagement_exception:
        response = self.client.get(reverse('tiermanagement'))
        self.assertRedirects(response, '/login/', 200)

    def test_tiermanagement_render_success(self):
        url = reverse('tiermanagement')
        response = self.client.get(url)
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'tiermanagement.html')

    def test_peca_pending_success(self):
        response = self.client.get(reverse('peca', args=(self.var,)))
        self.assertRedirects(response, '/pending/', 200)

    def test_peca_check_access(self
        tool = sys._getframe().f_code.co_name
        response = self.client.get(reverse('peca', checkAccess('Sai', tool)))
        self.assertRedirects(response, '/access/' + tool)

    def test_peca_exception:
        response = self.client.get(reverse('peca'))
        self.assertRedirects(response, '/login/', 200)

    def test_peca_render_success(self):
        url = reverse('peca')
        response = self.client.get(url)
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'peca.html')

    def test_diu_pending_success(self):
        response = self.client.get(reverse('diu', args=(self.var,)))
        self.assertRedirects(response, '/pending/', 200)

    def test_diu_check_access(self
        tool = sys._getframe().f_code.co_name
        response = self.client.get(reverse('diu', checkAccess('Sai', tool)))
        self.assertRedirects(response, '/access/' + tool)

    def test_diu_exception:
        response = self.client.get(reverse('diu'))
        self.assertRedirects(response, '/login/', 200)

    def test_diu_render_success(self):
        url = reverse('diu')
        response = self.client.get(url)
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, 'diu.html')                                  

                                         
